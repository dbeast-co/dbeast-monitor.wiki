# Installation instructions

## Installation files

The application package contains several parts:

- Application plugin for the Grafana OSS application
- Elasticsearch new cluster definition panel for the Grafana OSS application
- Backend application used for cluster management (adding or removing)
- Elasticsearch configurations: files with index templates for indexing analytics data
- Logstash configuration: Files with pipelines for data shipment
##  Elasticsearch configuration
- We recommend using a dedicated monitoring cluster, but you can use your existing cluster.
- All configuration files are placed in the **_setup -> es-config_** folder.
- All configurations can be processed via “Devs tools” in the Kibana.
- For the Kibana monitoring, the “Elasticsearch monitoring” feature in the prod cluster is supposed to be turned on (
  internally or with Metricbeat).
- Elasticsearch requires user permissions. For the correct application work, you need to define two users: **_dbeast-mon_**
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
    1. From the **_authentication-all-in-one.json_** file, copy the role and user definition to the Kibana "Dev Tools".
    2. Update the user passwords and ingest.
   
    ![./img/overview/UserPasswordUpdateAllInOne.jpg](./img/installation_guide/UserPasswordUpdateAllInOne.jpg)

**Note: This step is not mandatory; you can use any other user with relevant permissions (for example, an elastic user).**

- Copy the component templates from the **_all-components.json_** file to the Kibana "Dev Tools" and ingest them. 
- Copy the index templates from the **_all-templates.json_** file to the Kibana "Dev Tools" and ingest them.

# Logstash configuration

**Note: This procedure is not mandatory, but we strongly recommended using the dedicated Logstash.**

1. Extract the Logstash configuration files from the **_logstash_config.zip_**.
2. Update the Logstash configuration files:
   o In ALL configuration files, update the Elasticsearch outputs. If you have a dedicated monitoring cluster, add the
   requisites of your MONITORING Elasticsearch cluster, otherwise use your PRODUCTION cluster.

o In ALL configuration files, set up your Elasticsearch cluster ID in the input in the "[elasticsearch][cluster][id]"
field.

Note: You can obtain it from your cluster via the API:
GET /
Go to the cluster_uuid field.
o In the dbeast-mon-logstash-logs.conf file, go to the “path” field and update the path to the Logstash logs (default
path on Linux: /var/log/logstash).

o If you have defined the Logstash monitoring API, you should update the Logstash IP in the
dbeast-mon-logstash-metrics.conf file.

o In the files dbeast-mon-es-index-stats.conf, dbeast-mon-es-index-summary.conf, and dbeast-mon-es-shards-stats.conf,
update the requisites of the cluster you want to monitor (it is the PROD Elasticsearch cluster).

3. Copy the mon-logstash-logs.conf and the mon-logstash-metrics.conf files to EACH of the monitored Logstash config
   folders.
4. Add the pipeline definitions to the pipelines.yml file in the Logstash configuration folder.
   Note: You can copy it from the provided example file pipeline_each_logstash.yml. Check and update the pipeline
   configuration files path. You can use dedicated folder inside the configuration folder for the monitoring pipelines
   separation. For example:

5. Restart Logstash if the config.reload.automatic: true option is not defined.
6. Copy the mon-es-index-stats.conf, mon-es-index-summary.conf, and mon-es-shards-stats.conf configuration files to your
   MONITORING Logstash config folder.
7. Add the pipeline definitions to the pipelines.yml file in the Logstash configuration folder.
   You can copy it from the provided example file pipeline_monitoring.yml.
8. Run the Logstash process.
   You can check if all operational data exists by running the cat indices request from the Kibana “Dev Tools”.
   Note: The dbeast-es-shards* indices can appear after 5 minutes! If you do not see the dbeast-logstash-logs-*** index,
   it means that the path, that you defined for the Logstash logs is incorrect, or the Logstash did not catch the
   pipeline.
   GET _cat/indices/dbeast*

Backend setup
Note: The backend requires Java version 8 or higher.

1. Extract the backend application from the dbeast-monitor-backend-VERSION.zip file.
2. Edit the application configuration file: config/server. If desired, you can change the host and port or use the
   default settings.
3. To run the backend application:
   o For Linux users:
    Make the dbeast-monitor.sh script executable:
   chmod +x dbeast-monitor.sh
    Run the script:
   ./dbeast-toolkit.sh
   If you want the application to run permanently, use the command nohup:
   nohup ./dbeast-monitor.sh &
   o For Windows users:
    Run the dbeast-monitor.bat script:
   ./dbeast-monitor.bat
   Grafana configuration
   Grafana folders
   • For the Linux package manager users (yum, apt): Configuration folder - /etc/grafana Plugins folder -
   /var/lib/grafana/plugins
   • For the Linux users from zip file Configuration folder - <GRAFANA_DIR>/config Plugins folder - <GRAFANA_DIR>
   /data/plugins
   • For Windows user Configuration folder - <GRAFANA_DIR>\config Plugins folder - <GRAFANA_DIR>\data\plugins
   Note: Replace the "<GRAFANA_DIR>" with the actual directory where Grafana is installed on your system.
   Grafana setup
1. Install Grafana or use an existing one. The application has been tested with Grafana versions 9.x.
   Grafana installation guide can be found in the following link:
   https://grafana.com/docs/grafana/latest/setup-grafana/installation/
   The plugin in beta version doesn't have a signature, therefore you should change Grafana to the development mode or
   define it to allow plugins in the plugins list. Both options are located in the grafana.ini file that can be found in
   the Grafana configuration folder.

2. Set up the navigation in Grafana. Go to the grafana.ini file > feature_toggles part and add the following:
   [feature_toggles]

3. Restart Grafana.
   If you do not have the "JSON API datasource" plugin (marcusolsson-json-datasource) installed in Grafana, you can
   install it from the Plugins section (recommended), or copy and extract the marcusolsson-json-datasource.zip file into
   the Grafana plugins folder.

If you do not have the "Dynamic Text" plugin(a marcusolsson-dynamictext-panel) installed in Grafana, you can install it
from the Plugins section (recommended), or copy and extract the marcusolsson-dynamictext-panel.zip file into the Grafana
plugins folder.

4. Copy and extract the dbeast-dbeastmonitor-app.zip file into the Grafana plugins folder.
5. Copy and extract the dbeast-add_new_es_cluster-panel.zip file into the Grafana plugins folder.
6. Restart Grafana:
   In the Grafana Plugins page, there are two new plugins:

1) Enter the “Dbeast monitor” plugin page and enable it.

7. In the plugin Configuration page, enter the following settings:
   o Grafana host – Your current Grafana URL.
   o Username and password – Grafana credentials
   o Application host – Backend host URL that you defined in the backend setup.
   o    "Is replace keystore" checkbox – Check it in case you already have the backend installed and want to update your
   Grafana or backend settings.


8. Click "Test" to see if the Grafana is defined correctly.
9. If the status is “GREEN” press "Save" to save the settings, otherwise check that the credentials you have entered are
   correct, then click “Test” again.
10. For the Grafana version 9.5: To see the application icon on the home page (recommended), add the following
    configurations in the Grafana.ini file:
    [navigation.app_sections]
    dbeast-dbeastmonitor-app = root

After the changes are made, restart the Grafana.

Add a new cluster
Note: By the time of the new cluster setup, the backend process is supposed to be started.

1. Click "Add new cluster" in the Grafana application menu.

2. Enter information in the all required fields.

• Elasticsearch host – Enter the URL of one of your PROD cluster nodes.
• Kibana host – The address of your Kibana (including the port).
• Use authentication – Enter the username and password for your PROD cluster. If you set up +the authentication
definition from the Elasticsearch setup part define the “dbeast-prod” as the username.
• Monitoring host – Enter the URL of one of your MONITORING cluster nodes. If you are using the PROD cluster as the
monitoring cluster, enter the PROD URL.
• Use authentication – Enter the username and password for your MONITORING cluster. If you set up the authentication
definition from the Elasticsearch setup part define the “dbeast-mon” as the username.

4. Click "Test" for the cluster health check.
5. If the status is “GREEN” or “YELLOW” click "Save" to add a cluster to the application, otherwise test the cluster
   connection.

Congratulation! Your monitor is ready to use!
Similarly, you can add more clusters for monitoring.