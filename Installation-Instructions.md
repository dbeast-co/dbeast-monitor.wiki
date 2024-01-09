# Installation instructions

## Installation files

The latest stable version of "DBeast monitor" can be found on the [Release page](https://github.com/dbeast-co/dbeast-monitoring-for-elastic-stack/releases).


The application package contains several parts:

- Application plugin for the Grafana OSS application
- Elasticsearch new cluster definition panel for the Grafana OSS application
- Backend application used for cluster management (adding or removing)
- Elasticsearch configurations: Files with index templates for indexing analytics data
- Logstash configuration: Files with pipelines for data shipment
- Beats configuration: File with Beats configuration update

## Elasticsearch configuration

- We recommend using a dedicated monitoring cluster, but you can use your existing cluster.
- All configuration files are placed in the **_setup -> es-config_** folder.
- All configurations can be processed via “Devs tools” in the Kibana.
- For the Kibana monitoring, the “Elasticsearch monitoring” feature in the prod cluster is supposed to be turned on (
  internally or with Metricbeat).
- Elasticsearch requires user permissions. For the correct application work, you need to define two users: *
  *_dbeast-mon_**
  and **_dbeast-prod_**. You can define these users in following steps:
    * User for the Production cluster:
        1. From the **_authentication-prod.json_** file, copy the role and user definition to the Kibana "Dev Tools".
        2. Update the user password and ingest.

      ![./img/overview/UserPasswordUpdateProd.jpg](./img/installation_guide/UserPasswordUpdateProd.jpg)

    * User for the Monitoring cluster:
        1. From the **_authentication-mon.json_** file, copy the role and user definition to the Kibana "Dev Tools".
        2. Update the user password and ingest.

      ![./img/overview/UserPasswordUpdateMon.jpg](./img/installation_guide/UserPasswordUpdateMon.jpg)

    * If you have the same cluster for prod and mon:
        1. From the **_authentication-all-in-one.json_** file, copy the role and user definition to the Kibana "Dev
           Tools".
        2. Update the user passwords and ingest.

      ![./img/overview/UserPasswordUpdateAllInOne.jpg](./img/installation_guide/UserPasswordUpdateAllInOne.jpg)

    **Note: This step is not mandatory; you can use any other user with relevant permissions (for example, an elastic user).**


- Copy the component templates from the **_all-components.json_** file to the Kibana "Dev Tools" and ingest them.
- Copy the index templates from the **_all-templates.json_** file to the Kibana "Dev Tools" and ingest them.

# Logstash configuration

**Note: We strongly recommended using the dedicated Logstash.**

1. All configuration files are placed in the **_setup -> logstash_config_** folder. 
2. Update the Logstash configuration files:
   * Obtain the **_Cluster id_** from your cluster via the API:

     `GET /`

      Go to the cluster_uuid field.

     ![./img/overview/GetClusterUID.jpg](./img/installation_guide/GetClusterUID.jpg)

   * In ALL configuration files, set up your Elasticsearch cluster ID in the input in the "[elasticsearch][cluster][id]" field.

     ![./img/overview/ClusterUIDChangeExample.jpg](./img/installation_guide/ClusterUIDChangeExample.jpg)

   *  In the files **_dbeast-mon-es-index-stats.conf_**, **_dbeast-mon-es-index-summary.conf_**, **_dbeast-mon-es-ingest_pipelines-metrics.conf_**, 
   **_dbeast-mon-es-enrich_queue-metrics.conf_**,**_dbeast-mon-es-thread_pools.conf_**, and **_dbeast-mon-es-shards-stats.conf_**, 
   update the requisites of the cluster you want to monitor (it is the PROD Elasticsearch cluster).

     ![./img/overview/ChangeInputESCredentials.jpg](./img/installation_guide/ChangeInputESCredentials.jpg)

   * In the **_dbeast-mon-logstash-logs.conf_** file, go to the “path” field and update the path to the Logstash logs (default
  path on Linux: /var/log/logstash).

     ![./img/overview/ChangeLogstashLogsPath.jpg](./img/installation_guide/ChangeLogstashLogsPath.jpg)

   * If you have defined the Logstash monitoring API, you should update the Logstash IP in the **_dbeast-mon-logstash-metrics.conf_** file.

     ![./img/overview/ChangeLogstashMetricsIP.jpg](./img/installation_guide/ChangeLogstashMetricsIP.jpg)
   
   * In ALL configuration files, update the Elasticsearch outputs. If you have a dedicated monitoring cluster, add the
      requisites of your MONITORING Elasticsearch cluster, otherwise use your PRODUCTION cluster.

      ![./img/overview/ChangeOutputESCredentials.jpg](./img/installation_guide/ChangeOutputESCredentials.jpg)

3. Copy the **_mon-logstash-logs.conf_** and the **_mon-logstash-metrics.conf_** files to EACH of the monitored Logstash config
   folders.
4. Add the pipeline definitions to the **_pipelines.yml_** file in the Logstash configuration folder.

   **Note: You can copy it from the provided example file **_pipeline_each_logstash.yml_**. Check and update the pipeline
   configuration files path. You can use dedicated folder inside the configuration folder for the monitoring pipelines
   separation. For example:
   
     ![./img/overview/LogstashPipelineDefinition.jpg](./img/installation_guide/LogstashPipelineDefinition.jpg)

5. Restart Logstash if the `config.reload.automatic: true` option is not defined.
6. Copy the **_dbeast-mon-es-index-stats.conf_**, **_dbeast-mon-es-index-summary.conf_**, **_dbeast-mon-es-ingest_pipelines-metrics.conf_**,
   **_dbeast-mon-es-enrich_queue-metrics.conf_**,**_dbeast-mon-es-thread_pools.conf_**, and **_dbeast-mon-es-shards-stats.conf_** configuration files to your
   MONITORING Logstash config folder.
7. Add the pipeline definitions to the pipelines.yml file in the Logstash configuration folder.
   You can copy it from the provided example file pipeline_monitoring.yml.
8. Run the Logstash.
   You can check if all operational data exists by running the cat indices request from the Kibana “Dev Tools”.
   **Note: The dbeast-es-shards* indices can appear after 5 minutes! If you do not see the dbeast-logstash-logs-*** index,
   it means that the path, that you defined for the Logstash logs is incorrect, or the Logstash did not catch the
   pipeline.


   ```GET _cat/indices/dbeast*```


![./img/overview/CheckIsOperationalIndicesCreated.jpg](./img/installation_guide/CheckIsOperationalIndicesCreated.jpg)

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

You can use "dbeast-mon user" as a elasticsearch output credentials

# Backend setup

**Note: The backend requires Java version 8 or higher.

1. Extract the backend application from the dbeast-monitor-backend-VERSION.zip file.
2. Edit the application configuration file: config/server. If desired, you can change the host and port or use the
   default settings.
3. To run the backend application:
   - For Linux users:
     * Make the _**dbeast-monitor.sh**_ script executable:

       ` chmod +x dbeast-monitor.sh`

     * Run the script:
   
       `./dbeast-monitor.sh`
   
       If you want the application to run permanently, use the command nohup:
     
       ` nohup ./dbeast-monitor.sh &`
   - For Windows users:
     * Run the dbeast-monitor.bat script:
        `./dbeast-monitor.bat`

# Grafana configuration

## Grafana folders
   - For the Linux package manager users (yum, apt): Configuration folder - /etc/grafana Plugins folder -
   /var/lib/grafana/plugins
   - For the Linux users from zip file Configuration folder - <GRAFANA_DIR>/config Plugins folder - <GRAFANA_DIR>
   /data/plugins
   - For Windows user Configuration folder - <GRAFANA_DIR>\config Plugins folder - <GRAFANA_DIR>\data\plugins
   **Note: Replace the "<GRAFANA_DIR>" with the actual directory where Grafana is installed on your system.
##  Grafana setup

1. Install Grafana or use an existing one. The application has been tested with Grafana versions 9.4 to 9.10. 
   Grafana installation guide can be found in the following link:

   https://grafana.com/docs/grafana/latest/setup-grafana/installation/

   The plugin in beta version doesn't have a signature, therefore you should change Grafana to the development mode or
   define it to allow plugins in the plugins list. Both options are located in the grafana.ini file that can be found in
   the Grafana configuration folder.

    ![./img/overview/GrafanaChangeToDev.jpg](./img/installation_guide/GrafanaChangeToDev.jpg)

2. Set up the navigation in Grafana. Go to the **_grafana.ini file > feature_toggles_** part and add the following:

   [feature_toggles]

   topnav = false

   ![./img/overview/GrafanaSetupTopNav.jpg](./img/installation_guide/GrafanaSetupTopNav.jpg)

3. Restart Grafana.
4. If you do not have the "JSON API datasource" plugin (marcusolsson-json-datasource) installed in Grafana, you can install it using the following link:
   [https://grafana.com/grafana/plugins/marcusolsson-json-datasource/?tab=installation](https://grafana.com/grafana/plugins/marcusolsson-json-datasource/?tab=installation)

5. If you do not have the "Dynamic Text" plugin(a marcusolsson-dynamictext-panel) installed in Grafana, you can install it using the following link:
   [https://grafana.com/grafana/plugins/marcusolsson-dynamictext-panel/?tab=installation](https://grafana.com/grafana/plugins/marcusolsson-dynamictext-panel/?tab=installation)

6. Copy and extract the **_dbeast-dbeastmonitor-app-<VERSION>.zip_** files into the Grafana plugins folder.
7. Restart Grafana:
8. In the Grafana Plugins page, there are two new plugins:

    ![./img/overview/GrafanaPlugins.jpg](./img/installation_guide/GrafanaPlugins.jpg)

    Enter the “Dbeast monitor” plugin page and enable it.
    
    ![./img/overview/GrafanaEnablePluginPage.jpg](./img/installation_guide/GrafanaEnablePluginPage.jpg)

9. In the plugin Configuration page, enter the following settings:

    ![./img/overview/GrafanaApplicaionConfigurationPluginsPage.jpg](./img/installation_guide/GrafanaApplicaionConfigurationPluginsPage.jpg)

   - Grafana host – Your current Grafana URL.
   - Username and password – Grafana credentials
   - Application host – Backend host URL that you defined in the backend setup.
   - "Is replace keystore" checkbox – Check it in case you already have the backend installed and want to update your Grafana or backend settings.

10. Click "Test" to see if the Grafana is defined correctly.
11. If the status is “GREEN” press "Save" to save the settings, otherwise check that the credentials you have entered are
    correct, then click “Test” again.


