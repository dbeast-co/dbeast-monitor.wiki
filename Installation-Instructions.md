# Installation instructions

## Installation files

The latest stable version of "DBeast monitor" can be found on the [Release page](https://github.com/dbeast-co/dbeast-monitoring-for-elastic-stack/releases).


The application package contains several parts:

- Application plugin for the Grafana application
- Beats configuration: File with Beats configuration update

## Grafana Folder Locations
- **Linux (Package Manager - yum/apt)**
    - Configuration folder: `/etc/grafana`
    - Plugins folder: `/var/lib/grafana/plugins`

- **Linux (ZIP File Installation)**
    - Configuration folder: `<GRAFANA_DIR>/config`
    - Plugins folder: `<GRAFANA_DIR>/data/plugins`

- **Windows**
    - Configuration folder: `<GRAFANA_DIR>\config`
    - Plugins folder: `<GRAFANA_DIR>\data\plugins`

> **Note**: Replace `<GRAFANA_DIR>` with the actual directory where Grafana is installed.

---

## Grafana Setup

1. **Install Grafana or Use an Existing Installation**
    - Ensure Grafana version **10.1 or newer** is installed.
    - Follow the [Grafana installation guide](https://grafana.com/docs/grafana/latest/setup-grafana/installation/).

2. **Configure Grafana in Development Mode (Optional)**  
   For unsigned (dev version) plugins, enable development mode or explicitly allow the plugins in the `grafana.ini` file, located in the configuration folder.

   Update the `grafana.ini` file as needed:
   ![Change Grafana to Development Mode](./img/installation_guide/GrafanaChangeToDev.jpg)

3. **Restart Grafana**

4. **Install Required Plugins**
    - **JSON API Datasource Plugin**
        - Plugin: `marcusolsson-json-datasource`
        - Installation Guide: [JSON API Datasource](https://grafana.com/grafana/plugins/marcusolsson-json-datasource/?tab=installation)

    - **Dynamic Text Plugin**
        - Plugin: `marcusolsson-dynamictext-panel`
        - Installation Guide: [Dynamic Text Plugin](https://grafana.com/grafana/plugins/marcusolsson-dynamictext-panel/?tab=installation)

    - **Business Satellite (Grafana HTTP API) Plugin**
        - Plugin: `volkovlabs-grapi-datasource`
        - Installation Guide: [Business Satellite Plugin](https://grafana.com/grafana/plugins/volkovlabs-grapi-datasource/?tab=overview)

5. **Add DBeast Plugins**
    - Extract the `dbeast-dbeastmonitor-app-<VERSION>.zip` file (or `dbeast-dbeastmonitor-app-<VERSION>.tar.gz` for Linux users) into the Grafana plugins folder.

6. **Restart Grafana**

7. **Verify Plugin Installation**
    - Navigate to the Grafana Plugins page.
    - Enable the "DBeast Monitor" plugin:
      ![Enable DBeast Plugins](./img/installation_guide/GrafanaEnablePlugin.jpg)


# Logstash configuration

**Note: We strongly recommended using the dedicated Logstash.**

## For the automated configuration files generation:
For the configuration files generation, use the [Add new cluster](./img/installation_guide/AddNewCluster) dashboard.

# Beats setup

**Note: You can leverage your existing Metricbeats and Filebeats deployments. However, you'll need to incorporate 'elasticsearch.cluster.id' into their configurations.** 

## Metricbeat:
Metricbeat documentation can be found in the following link:

[https://www.elastic.co/guide/en/beats/metricbeat/current/metricbeat-installation-configuration.html](https://www.elastic.co/guide/en/beats/metricbeat/current/metricbeat-installation-configuration.html)

Setup cluster id in the **metricbeat.yml** file within the processors block:

```
processors:
  - add_fields:
    target: elasticsearch
    fields:
      cluster.id: <CLUSTER_ID>
```

You can use "dbeast-mon user" as an elasticsearch output credentials

For the Linux users - Uncomment diskio option in the System modules

![./img/overview/BeatsInstallation.jpg](./img/installation_guide/BeatsInstallation.jpg)

## Filebeat
Filebeat documentation can be found in the following link:

[https://www.elastic.co/guide/en/beats/filebeat/current/filebeat-installation-configuration.html](https://www.elastic.co/guide/en/beats/filebeat/current/filebeat-installation-configuration.html)

Setup cluster id in the **filebeat.yml** file within the processors block:

```
processors:
  - add_fields:
    target: elasticsearch
    fields:
      cluster.id: <CLUSTER_ID>
```
