# Add a new cluster

`Note: By the time of the new cluster setup, the backend process is supposed to be started.`

1. Click "Add new cluster" in the Grafana application menu.
   ![./img/add_new_cluster/GrafanaAddNewClusterPage.jpg](./img/add_new_cluster/GrafanaAddNewClusterPage.jpg)
   
2. Enter information in the all required fields.

   ![./img/add_new_cluster/new_cluster.png](./img/add_new_cluster/new_cluster.png)

   - Elasticsearch host – Enter the URL of one of your PROD cluster nodes.
   - Kibana host – The address of your Kibana (including the port).
   - Use authentication – Enter the username and password for your PROD cluster. If you set up +the authentication definition from the Elasticsearch setup part define the “dbeast-prod” as the username.
   - Monitoring host – Enter the URL of one of your MONITORING cluster nodes. If you are using the PROD cluster as the monitoring cluster, enter the PROD URL.
   - Use authentication – Enter the username and password for your MONITORING cluster. If you set up the authentication definition from the Elasticsearch setup part define the “dbeast-mon” as the username.
   - Click "Test" for the cluster health check.
   - If the status is “GREEN” or “YELLOW” click "Save" to add a cluster to the application, otherwise test the cluster connection.

**Similarly, you can add more clusters for monitoring.**
### **Congratulation! Your monitor is ready to use!**

