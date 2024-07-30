# Add a new cluster

## Adding a New Cluster to Grafana

1. Navigate to Add New Cluster
   In the Grafana application menu, click "Add new cluster."
   ![./img/add_new_cluster/GrafanaAddNewClusterPage.jpg](./img/add_new_cluster/GrafanaAddNewClusterPage.jpg)

2. Fill in Required Fields
   Enter all the required information in the fields provided.

   ![./img/add_new_cluster/new_cluster.png](./img/add_new_cluster/new_cluster.png)

### "Source connection" setup

- Elasticsearch Host: Enter the URL of one of your PROD cluster nodes.
- Kibana Host: Enter the address of your Kibana, including the port.
- Use Authentication: Enter the username and password for your PROD cluster. If you have set up authentication from the Elasticsearch setup, use "dbeast-prod" as the username.
- Monitoring Host: Enter the URL of one of your MONITORING cluster nodes. If you are using the PROD cluster as the monitoring cluster, enter the PROD URL.
- Use Authentication: Enter the username and password for your MONITORING cluster. If you have set up authentication from the Elasticsearch setup, use "dbeast-mon" as the username.
- Test Connection: Click "Test" to check the cluster health.
- Save Cluster: If the status is “GREEN” or “YELLOW,” click "Save" to add the cluster to the application. Otherwise, troubleshoot the connection.

### "Cluster inject configuration" setup

1. Press Download Button.

   Once the status is “GREEN” or “YELLOW,” the "Download" button will become active. You can then download all or part of the Elasticsearch configurations.
   ![./img/add_new_cluster/new_cluster_after_test.png](./img/add_new_cluster/new_cluster_after_test.png)
2. Unpack Configuration Files

   Unpack and copy the configuration files from **_ESConfigurationFiles.zip_** to your monitoring cluster. It is recommended to use the same folder structure as in the archive for multi-cluster installations.
3. Fix and Copy Pipelines Configuration
   
   Copy the content of the generated **_pipelines.yml_** file into the Monitoring Logstash config folder **_pipelines.yml_** file 
   and update the Logstash configuration folder path.
   ![./img/add_new_cluster/change_config_path.png](./img/add_new_cluster/change_config_path.png)
4. Restart Logstash

   Restart Logstash if auto.reload is not defined.

### "Logstash inject configuration" setup

1. Add Logstash Configurations

   Add one or more Logstash instances.
   ![./img/add_new_cluster/add_new_logstash.png](./img/add_new_cluster/add_new_logstash.png)
    - Server Address: Unique host of your Logstash server, used as the folder name in the configuration files.
    - Logstash API: Logstash monitoring API, default is **_localhost:9600_** if not changed in Logstash configuration.
    - Logstash Logs Folder: Full path to the Logstash log folder. The default Linux logs folder is **_/var/log/logstash_**.
2. Setup Configuration Files

   After saving one or more Logstash instances, download the configuration files, add them to each Logstash instance, 
   and include them in the **_pipelines.yml_** file.
   ![./img/add_new_cluster/download_logstash_config.png](./img/add_new_cluster/download_logstash_config.png)

   Update the Logstash configuration folder path in the **_pipelines.yml_** file.
   ![./img/add_new_cluster/change_config_path_ls.png](./img/add_new_cluster/change_config_path_ls.png)

3. Restart Logstash

   Restart Logstash if auto.reload is not defined.


## **Congratulations! Your Monitor is Ready to Use!**

**You can add more clusters for monitoring similarly.**
