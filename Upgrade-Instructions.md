# Upgrade Instructions

## **Version 2.1.2**
1. Replace the "DBeast monitor" application plugin with the new version.
2. Re-enable the plugin on Grafana's **Plugins** page.

## **Version 2.1.1**
1. Replace the "DBeast monitor" application plugin with the new version.
2. Re-enable the plugin on Grafana's **Plugins** page.

## **Version 2.1.0**
1. Replace the "DBeast monitor" application plugin with the new version.
2. Re-enable the plugin on Grafana's **Plugins** page.
3. Logstash Shards Pipeline Update

If your Elasticsearch cluster contains indices with multiple replicas, you need to update the Logstash **`dbeast-mon-es-shards-stats`** pipeline to prevent duplicate shard statistics from replica shards.

We recently updated the **`dbeast-mon-es-shards-stats`** pipeline. Please apply the update using one of the following methods:

## Option 1 – Replace the Pipeline Configuration

1. Open **Add New Cluster** in DBeast Monitor.
2. Click **Test**.
3. Download the **Production Cluster Configuration** package.
4. In your **Cluster Monitoring Logstash**, replace the existing **`dbeast-mon-es-shards-stats`** pipeline configuration with the downloaded version.

## Option 2 – Manually Update the Pipeline

Open the **`dbeast-mon-es-shards-stats`** pipeline configuration in Logstash and update the **Calculate rates** section.

### Before

```ruby
# Calculate rates

aggregate {
  id => "AGGREGATE-Calculate-rates"
  task_id => "%{[elasticsearch][cluster][id]}:%{[elasticsearch][index][name]}:%{[elasticsearch][shard][number]}:%{[elasticsearch][shard][primary]}"
  code => "
     require 'date';
     #Date in seconds
     sample_date = Time.now.to_i;
     event.set('sample_date', sample_date);
     #Calculate rates
     if map.key?('last_sample_date')
       date_diff = ( sample_date - map['last_sample_date'] )
```

### After

```ruby
# Calculate rates

aggregate {
  id => "AGGREGATE-Calculate-rates"
  task_id => "%{[elasticsearch][cluster][id]}:%{[elasticsearch][index][name]}:%{[elasticsearch][shard][number]}:%{[elasticsearch][shard][primary]}"
  code => "
     require 'date';
     #Date in seconds
     sample_date = Time.now.to_i;
     event.set('sample_date', sample_date);
     #Calculate rates
     if map.key?('last_sample_date')
       date_diff = ( sample_date - map['last_sample_date'] )

       #Delete events from multiple replicas in the index
       if date_diff == 0
         event.cancel();
       end
```

This change prevents Logstash exceptions when an index has multiple replica shards.


## **Version 2.0.6**
1. Replace the Grafana application with the new version.
 ## **Version 2.0.5**

1. Replace the Grafana application with the new version.
2. Redeploy the following Logstash configuration files to address bug [#231](https://github.com/dbeast-co/dbeast-monitor/issues/231) - Incorrect verification mode definition for Logstash 9+:
    - **`dbeast-mon-es-enrich_queue-metrics.conf`**
    - **`dbeast-mon-es-ingest_pipelines-metrics.conf`**

   **Alternative:** Manually update the verification mode in these files by changing:
    - **From:** `ssl_certificate_verification => false`
    - **To:** `ssl_verification_mode => none`

## **Version 2.0.4**

1. Replace the Grafana application with the new version.

## **Version 2.0.0**

### **Important! This version is not backward-compatible.**
You can use the preview version data, but the minimal Grafana version is 10.1

## **Version 1.0.3**

1. Replace the Grafana application with the new version.
2. Update the **`dbeast-mon-tsds-logstash-metrics-mapping-component`** in Elasticsearch. Use the **`all-templates`** file from the **Setup** folder.
3. Replace the following files in all monitored Logstash instances:
   - **`dbeast-mon-logstash-logs.conf`**
   - **`dbeast-mon-logstash-metrics.conf`**

## **Version 1.0.2**

1. Replace the Grafana application with the new version.
2. **For on-prem installations**:
   - Update the **`dbeast-mon-tsds-es-index-stats-mapping-component`** in Elasticsearch using the **`all-templates`** file in the **Setup** folder.
   - Perform a rollover on the **`dbeast-mon-tsds-es-index-stats`** index.

## **Version 1.0.1**

1. Replace the Grafana application with the new version.
2. Update the **`dbeast-mon-tsds-logstash-metrics-mapping-component`** in Elasticsearch using the **`all-templates`** file in the **Setup** folder.
3. Perform a rollover on the **`dbeast-mon-tsds-logstash-metrics`** index.

## **Version 1.0.0**

1. Replace the Grafana application with the new version.
2. Update and replace the following Logstash configuration files:
   - **`dbeast-mon-es-index-stats.conf`**
   - **`dbeast-mon-es-indices-summary.conf`**
   - **`dbeast-mon-logstash-logs.conf`** (in every production Logstash instance).
3. Update Elasticsearch templates.
4. Perform a rollover on all **`dbeast*`** indices.

---

## **Version 0.8.1**

### **Important! This version is not backward compatible.**

Due to major changes in the data structure, reinstalling the system is advised. Carrying over old data is possible but will require substantial adjustments.  
**Contact support for guidance or assistance with the upgrade.**

---

## **Version 0.7.1**

1. Replace the Grafana application with the new version.
2. Update and replace the **`dbeast-mon-es-ingest_pipelines-metrics.conf`** Logstash configuration file.

---

## **Version 0.7.0**

### **Backend Upgrade**

1. Remove the existing backend application.

### **Elasticsearch Configurations Upgrade**

1. Import the component and index templates:
   - Copy templates from the **`all-components.json`** file in the **`upgrade`** folder, and ingest them into Elasticsearch via Kibana Dev Tools.
   - Copy templates from the **`all-templates.json`** file in the **`upgrade`** folder, and ingest them into Elasticsearch via Kibana Dev Tools.

### **Logstash Configurations Upgrade**

1. Update the **`dbeast-mon-es-index-stats.conf`** configuration file based on the instructions provided in the [Installation Guide](https://github.com/dbeast-co/dbeast-monitor/wiki/Installation-Instructions#logstash-configuration).
2. Replace the updated file in the Logstash configuration folder.
3. Restart Logstash if changes require a restart.

### **Grafana Upgrade**

1. If required, install the "Grafana HTTP API" plugin (**volkovlabs-grapi-datasource**) via the [plugin page](https://grafana.com/grafana/plugins/volkovlabs-grapi-datasource/?tab=overview).
2. Extract and replace the **`dbeast-dbeastmonitor-app-<VERSION>.zip`** file in the Grafana plugins folder.
3. Restart Grafana.
4. Disable and then enable the plugin in the Grafana Plugins page for the changes to take effect.

---

If further clarification or assistance is needed during the upgrade process, feel free to contact support.
