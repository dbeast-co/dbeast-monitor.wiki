# External API Guide (Kubernetes / automation)

The DBeast Monitor plugin exposes backend REST resources that external systems (Kubernetes operators, Jobs, init containers, CI/CD, scripts) can use to register or remove an Elasticsearch cluster **without the UI**.

Two endpoints are intended for automation:

| Endpoint | Purpose |
|----------|---------|
| `POST /add_cluster_api` | Create all Grafana data sources for a monitored cluster |
| `POST /delete_cluster_api` | Delete all Grafana data sources belonging to a cluster |

## Calling the API

Plugin resources are served through the Grafana backend:

```
<GRAFANA_URL>/api/plugins/dbeast-dbeastmonitor-app/resources/<endpoint>
```

Example: `https://grafana.example.com/api/plugins/dbeast-dbeastmonitor-app/resources/add_cluster_api`

- **Method:** `POST`
- **Content-Type:** `application/json`
- **Authentication:** Grafana authenticates the call itself. Use a Grafana **service account token** (`Authorization: Bearer <token>`) or basic auth. The service account needs permission to access the plugin resources (Editor/Admin role) .
- The plugin additionally uses the Grafana credentials given inside the request body (`cluster_connection_settings.mon.grafana`) to create/delete data sources through Grafana's own HTTP API, so that account/token user must be allowed to manage data sources (Admin).
- Timeout of each outgoing call made by the plugin (Elasticsearch / Grafana) is 10 seconds.
- Trailing `/` of any `host` value is removed automatically.
- Both APIs take their own JSON body (described below). Fields not listed for an API are ignored.

## Add cluster API
`POST <GRAFANA_URL>/api/plugins/dbeast-dbeastmonitor-app/resources/add_cluster_api`

Registers a cluster in Grafana by creating its data sources.

### Request JSON

```json
{
  "cluster_connection_settings": {
    "prod": {
      "elasticsearch": {
        "host": "https://prod-es.example.com:9200",
        "authentication_enabled": true,
        "username": "monitor_user",
        "password": "secret"
      },
      "kibana": {
        "host": "https://prod-kibana.example.com:5601",
        "authentication_enabled": true,
        "username": "monitor_user",
        "password": "secret"
      }
    },
    "mon": {
      "elasticsearch": {
        "host": "https://mon-es.example.com:9200",
        "authentication_enabled": true,
        "username": "monitor_user",
        "password": "secret"
      },
      "grafana": {
        "host": "http://grafana.example.com:3000",
        "authentication_enabled": true,
        "username": "admin",
        "password": "secret"
      }
    }
  }
}
```

### Fields

| Field | Required | Description |
|-------|----------|-------------|
| `cluster_connection_settings.prod.elasticsearch` | yes | The monitored (production) Elasticsearch cluster. Queried to read the cluster name and UUID (the cluster ID). |
| `cluster_connection_settings.prod.kibana` | yes | Kibana of the monitored cluster; used for the Kibana data source. |
| `cluster_connection_settings.mon.elasticsearch` | yes | The monitoring Elasticsearch cluster that stores the monitoring data; used for the monitoring data sources. |
| `cluster_connection_settings.mon.grafana` | yes | Grafana instance in which the data sources are created. |

Each connection object has the same fields:

| Field | Type | Description |
|-------|------|-------------|
| `host` | string | Full URL including scheme and port. Required (empty host -> error `host is empty`). |
| `authentication_enabled` | bool | When `true`, HTTP basic auth is sent with `username`/`password`. |
| `username` | string | Basic-auth user (used when authentication is enabled). |
| `password` | string | Basic-auth password (used when authentication is enabled). |

`cluster_id` is not needed: the ID is taken from the production Elasticsearch cluster. For HTTPS hosts with `authentication_enabled: true`, TLS certificate verification is skipped by the plugin.
### Behavior

1. Decodes the body and strips trailing `/` from hosts.
2. Connects to `prod.elasticsearch` and reads the cluster **name** and **cluster UUID**. The UUID is used as the cluster ID (the `cluster_id` field in the request is not used here).
3. Builds the data source set from built-in templates (`Elasticsearch-direct-mon…`, `Elasticsearch-direct-prod…`, `Kibana-direct…`, `Elasticsearch-mon…`, `Elasticsearch:…`) filled with the cluster name, UUID and the connection settings. Every data source name ends with `--<cluster UUID>` (e.g. `<template prefix><cluster name>--<uuid>`), which is how the application recognizes the data sources that belong to a cluster.
4. Connects to Grafana (`mon.grafana`) and **deletes all existing data sources whose name ends with the cluster UUID** (so the call refreshes/updates the cluster).
5. Lists the data sources currently in Grafana and creates each template data source that is not already present by name.
6. Returns `{"status":"done"}`.

Note: data source creation only fails on transport errors; a non-2xx answer from Grafana (e.g. 401/403) is not checked, so done does not guarantee every data source was created. Verify via GET /api/datasources if needed.

The call is therefore **idempotent**: repeating it recreates the data sources for that cluster with the latest credentials/hosts. Changing the connection settings and calling it again is the way to update a cluster.

### Example

```bash
curl -X POST \
  "https://grafana.example.com/api/plugins/dbeast-dbeastmonitor-app/resources/add_cluster_api" \
  -H "Authorization: Bearer $GRAFANA_TOKEN" \
  -H "Content-Type: application/json" \
  -d @add_cluster.json
```

### Responses

| Result | Body |
|--------|------|
| Success | `{"status":"done"}` |
| Failure | `{"error":"<message>"}` |

Failure causes: invalid JSON; empty `host`; prod Elasticsearch unreachable / bad credentials (cluster info request fails); Grafana unreachable or lacking permission; data source deletion or creation failure.

> **Important:** this handler sends the HTTP status `200` before processing, so errors are reported in the body as `{"error": ...}` while the HTTP status is still `200`. Automation must check the response body (`status == "done"`) and not only the status code. Because processing is not transactional, a failure midway can leave the cluster partially created; simply call the API again.

## Delete cluster API
`POST <GRAFANA_URL>/api/plugins/dbeast-dbeastmonitor-app/resources/delete_cluster_api`

Removes a cluster from Grafana.

### Request JSON

```json
{
  "cluster_id": "k3B8xT2eR0yQwLz9AbCdEg",
  "cluster_connection_settings": {
    "mon": {
      "grafana": {
        "host": "http://grafana.example.com:3000",
        "authentication_enabled": true,
        "username": "admin",
        "password": "secret"
      }
    }
  }
}
```

### Fields

| Field | Required | Description |
|-------|----------|-------------|
| `cluster_id` | yes | UUID of the production Elasticsearch cluster (the suffix of its data source names). Matching is by name suffix, so use the full UUID. |
| `cluster_connection_settings.mon.grafana.host` | yes | Full Grafana URL including scheme and port. |
| `cluster_connection_settings.mon.grafana.authentication_enabled` | no | When `true`, HTTP basic auth is sent with `username`/`password`. |
| `cluster_connection_settings.mon.grafana.username` | no | Basic-auth user (used when authentication is enabled). |
| `cluster_connection_settings.mon.grafana.password` | no | Basic-auth password (used when authentication is enabled). |

Elasticsearch and Kibana settings are not needed; they are never contacted. The cluster ID is not looked up: if the Elasticsearch cluster is already gone, pass the UUID that was used when the cluster was added.
### Behavior

1. Decodes the body and strips trailing `/` from hosts.
2. Validates `cluster_id`. If empty -> `400` with `{"error":"error while parsing cluster ID"}`.
3. Connects to Grafana (`mon.grafana`) and lists all data sources.
4. **Deletes every data source that belongs to the cluster, i.e. all data sources the application created for it**: each data source whose name ends with `cluster_id` is deleted one by one (`DELETE /api/datasources/name/<name>`). Data sources of other clusters and unrelated data sources are not touched. The same rule is used by the UI delete button.
5. Stops at the first failed deletion and returns `500`; data sources deleted before the failure stay deleted, so the call can simply be repeated.
6. Returns `{"status":"done"}`. If no data source matches, nothing is deleted and the call still succeeds.

### Example

```bash
curl -X POST \
  "https://grafana.example.com/api/plugins/dbeast-dbeastmonitor-app/resources/delete_cluster_api" \
  -H "Authorization: Bearer $GRAFANA_TOKEN" \
  -H "Content-Type: application/json" \
  -d @delete_cluster.json
```

### Responses

| HTTP | Body | Reason |
|------|------|--------|
| 200 | `{"status":"done"}` | Data sources deleted (or none found) |
| 400 | `{"error":"..."}` | Invalid JSON or missing `cluster_id` |
| 500 | `{"error":"..."}` | Grafana client creation failed (e.g. empty host), Grafana unreachable, or deletion failed |

> `cluster_id` is the Elasticsearch cluster UUID (the suffix of the data source names). Matching is by name suffix, so always use the full UUID.

## 4. Kubernetes usage

Typical pattern: a `Job` (or Helm hook / init container) calls `add_cluster_api` after the Elasticsearch cluster is deployed and `delete_cluster_api` (pre-delete hook / finalizer) when it is removed. Keep the credentials in Secrets and render the JSON from them.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: dbeast-register-cluster
spec:
  backoffLimit: 3
  template:
    spec:
      restartPolicy: OnFailure
      containers:
        - name: register
          image: curlimages/curl:8.8.0
          env:
            - name: GRAFANA_URL
              value: http://grafana.monitoring.svc:3000
            - name: GRAFANA_TOKEN
              valueFrom:
                secretKeyRef: { name: grafana-sa, key: token }
          command: ["/bin/sh", "-c"]
          args:
            - |
              out=$(curl -sS -X POST \
                "$GRAFANA_URL/api/plugins/dbeast-dbeastmonitor-app/resources/add_cluster_api" \
                -H "Authorization: Bearer $GRAFANA_TOKEN" \
                -H "Content-Type: application/json" \
                -d @/config/add_cluster.json)
              echo "$out"
              echo "$out" | grep -q '"status":"done"'
          volumeMounts:
            - { name: payload, mountPath: /config }
      volumes:
        - name: payload
          secret:
            secretName: dbeast-add-cluster-payload
```

The final `grep` makes the Job fail (and retry) when the body contains an error, which is required because `add_cluster_api` can return HTTP 200 on failure.

For delete, use the same Job with the `delete_cluster_api` URL and the delete payload.

## 5. Other resources (UI-oriented)

`/new_cluster`, `/test_cluster`, `/add_cluster`, `/save`, `/delete_cluster/<id>`, `/deploy_elasticsearch_configuration`, `/versions`, and the download endpoints are used by the plugin UI. `/add_cluster` returns the generated data source templates without creating them, and `/delete_cluster/<id>` is a no-op placeholder (it does **not** delete anything) — use the `_api` variants for automation.
