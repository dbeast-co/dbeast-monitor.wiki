# Upgrade instructions

## Version 1.0.2
1. Replace the Grafana application with the new version
2. If you use an on-prem version:
- Update the dbeast-mon-tsds-es-index-stats-mapping-component in the Elasticsearch from the all-templates file in the Setup folder
- Rollover dbeast-mon-tsds-es-index-stats index

## Version 1.0.1
1. Replace the Grafana application with the new version
2. Update the dbeast-mon-tsds-logstash-metrics-mapping-component in the Elasticsearch from the all-templates file in the Setup folder
3. Rollover dbeast-mon-tsds-logstash-metrics index

## Version 1.0.0
1. Replace the Grafana application with the new version
2. Update and replace the dbeast-mon-es-index-stats.conf Logstash configuration file
3. Update and replace the dbeast-mon-es-indices-summary.conf Logstash configuration file
4. Update and replace the dbeast-mon-logstash-logs.conf Logstash configuration file in each production Logstash
5. Update Elasticsearch templates
6. Rollover all dbeast* indices

Please contact us if you need explanations or assistance with the upgrade.

## Version 0.8.1
### **Attention! This version is not compatible with previous versions!**

Due to changes in the data structure, we recommend reinstalling the system from scratch. Using old data is possible but requires a considerable number of modifications. 
Please contact us if you need explanations or assistance with the upgrade.



## Version 0.7.1
1. Replace the Grafana application with the new version
2. Update and replace the dbeast-mon-es-ingest_pipelines-metrics.conf Logstash configuration file 


## Version 0.7.0
### Backend upgrade
1. Delete backend application

### Elasticsearch configurations upgrade
1. From the **_upgrade_** folder, copy the component templates from the **_all-components.json_** file into the Kibana "Dev Tools" and ingest them.
2. From the **_upgrade_** folder, copy the index templates from the **_all-templates.json_** file into the Kibana "Dev Tools" and ingest them.

### Logstash configurations upgrade
1. From the **_upgrade_** folder, fix the **_dbeast-mon-es-index-stats.conf_** file, as described in the 
[Installation instructions](https://github.com/dbeast-co/dbeast-monitor/wiki/Installation-Instructions#logstash-configuration), 
and copy it into your Logstash configuration folder 
2. Restart Logstash (if required) 

### Grafana upgrade
1. If you do not have the "Grafana HTTP API" plugin(a volkovlabs-grapi-datasource) installed in Grafana, you can install it using the following link:
   [https://grafana.com/grafana/plugins/volkovlabs-grapi-datasource/?tab=overview](https://grafana.com/grafana/plugins/volkovlabs-grapi-datasource/?tab=overview)
2. Copy, extract and replace the **_dbeast-dbeastmonitor-app-<VERSION>.zip_** files in the Grafana plugins folder.
3. Restart Grafana
4. Disable and Enable the Plugin in the Grafana Plugins page
   ![./img/overview/GrafanaEnablePluginPage.jpg](./img/installation_guide/GrafanaEnablePluginPage.jpg)