# Add a new cluster

## Adding a New Cluster to Grafana

1. Navigate to Add New Cluster
   In the Grafana application menu, click "Add new cluster."
   ![./img/add_new_cluster/new_cluster_container.png](./img/add_new_cluster/new_cluster_container.png)

2. Fill in Required Fields
   Enter all the required information in the fields provided.

   ![./img/add_new_cluster/new_cluster_example.png](./img/add_new_cluster/new_cluster_example.png)

### "Source connection" setup

- Elasticsearch Host: Enter the URL of one of your PROD cluster nodes.
- Kibana Host: Enter the address of your Kibana, including the port.
- Use Authentication: Enter the username and password for your PROD cluster. If you have set up authentication from the Elasticsearch setup, use "dbeast-prod" as the username.
- Monitoring Host: Enter the URL of one of your MONITORING cluster nodes. If you are using the PROD cluster as the monitoring cluster, enter the PROD URL.
- Use Authentication: Enter the username and password for your MONITORING cluster. If you have set up authentication from the Elasticsearch setup, use "dbeast-mon" as the username.
- Test Connection: Click "Test" to check the cluster health.

### "Monitoring Cluster Injection" Setup
In this section, you'll configure settings to be injected into Elasticsearch:

- **Inject Index Templates**: Inject all necessary index templates for the application to function correctly.
   - Note: If the templates already exist, they will be overwritten.

- **Inject ILM Policies**: Inject all required ILM (Index Lifecycle Management) policies for the application to work properly.
   - **Important**: Uncheck this checkbox if you already have these policies and have made the necessary changes. If the checkbox is checked, the existing ILM policies will be overwritten.

- **Inject First Indices**: Inject all necessary first indices (such as tasks and corrupted data indices) for the application to operate correctly.
   - **Note**: If you already have these indices, you can uncheck this checkbox to avoid overwriting them.


#### If the status is “GREEN” or “YELLOW,” click "Add" to add the cluster to the application. Otherwise, troubleshoot the connection.
At this point, the application will perform the following steps:
- Add all selected definitions to the monitoring Elasticsearch.
- Generate all selected configurations from the "Cluster Inject Configuration" section, inject them into the Logstash pod that is part of the application set, and activate them.
- Add all required data sources to Grafana.

## **Congratulations! Your Monitor is Ready to Use!**

**You can add more clusters for monitoring similarly.**

### "Logstash inject configuration" setup

**Important**: his configuration is used for monitoring production Logstash instances.

1. Add Logstash Configurations

   Add one or more Logstash instances.
   ![./img/add_new_cluster/add_new_logstash_container.png](./img/add_new_cluster/add_new_logstash_container.png)
    - Server Address: Unique host of your Logstash server, used as the folder name in the configuration files.
    - Logstash API: Logstash monitoring API, default is **_localhost:9600_** if not changed in Logstash configuration.
    - Logstash Logs Folder: Full path to the Logstash log folder. The default Linux logs folder is **_/var/log/logstash_**.
2. Setup Configuration Files

   After saving one or more Logstash instances, download the configuration files, add them to each Logstash instance, 
   and include them in the **_pipelines.yml_** file.
   ![./img/add_new_cluster/download_logstash_config_container.png](./img/add_new_cluster/download_logstash_config_container.png)

   Update the Logstash configuration folder path in the **_pipelines.yml_** file.
   ![./img/add_new_cluster/change_config_path_ls.png](./img/add_new_cluster/change_config_path_ls.png)

3. Restart Logstash

   Restart Logstash if auto.reload is not defined.



