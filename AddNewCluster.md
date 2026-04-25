# Add a new cluster

The OnPrem version contains only the DBeast application plugin. You must manually install and configure Logstash.

### Prerequisites

Elasticsearch clusters privileges:
- Production cluster:
  * cluster:monitor
  * cluster:mange
  * indices: ".monitoring-*" - "read", "read_cross_cluster"
  * indices: "*" - "monitor"
    ```
    PUT /_security/role/dbeast-prod-role
    {
      "cluster": [
        "monitor",
        "manage"
      ],
      "indices": [
        {
          "names": [
            ".monitoring-*"
          ],
          "privileges": [
            "read",
            "read_cross_cluster"
          ],
          "allow_restricted_indices": false
        },
        {
          "names": [
            "*"
          ],
          "privileges": [
            "monitor"
          ]
        }
      ],
      "metadata": {
        "created_by": "DBeast monitor application"
      }
    }
    ```
- Monitoring cluster:
  * cluster:monitor
  * cluster:mange_index_templates
  * cluster:mange_ilm
  * cluster:mange_ingest_pipelines
  * indices: "dbeast-*", "metricbeat-*", "filebeat-*", ".monitoring-*" - "all"
    ```
    PUT /_security/role/dbeast-mon-role
    {
      "cluster": [
        "monitor",
        "manage_index_templates",
        "manage_ilm",
        "manage_ingest_pipelines"
      ],
      "indices": [
        {
          "names": [
            "dbeast-*",
            "metricbeat-*",
            "filebeat-*",
            ".monitoring-*"
          ],
          "privileges": [
            "all"
          ]
        }
      ]
    }
    ```

### 1. Navigate to "Add New Cluster"

- In the Grafana application menu, click **"Add New Cluster"** to begin the configuration process.  
  ![Navigate to Add New Cluster](./img/add_new_cluster/AddNewCluster.jpg)

---

### 2. Fill in the Required Fields

- Enter all the required information in the provided fields.

  ![Add New Cluster Page](./img/add_new_cluster/AddNewClusterPageAfterTestOnPrem.jpg)

   - **Elasticsearch Host**: Provide the URL of one of your **PROD cluster** nodes.
   - **Kibana Host**: Enter the address of your Kibana instance, including the port (optional).
   - **Use Authentication**: Add the username and password for your **PROD cluster**.
   - **Monitoring Host**: Enter the URL of a monitoring cluster node. If monitoring uses the PROD cluster, provide the same PROD URL.
   - **Use Authentication**: Add the username and password for your **MONITORING cluster**.
   - **Test Connection**: Click the **Test** button to check the cluster health.
   - **Add Cluster**: If the connection's status is **GREEN** or **YELLOW**, click **Add** to finalize the addition. If the status is otherwise, troubleshoot the connection.

---

### 3. Monitor Cluster Injection Deployment

- For the application to function correctly, it needs to inject several index templates, ILM policies, and indices definitions into your **MONITORING cluster**.
  This process is performed automatically when clicking the **Deploy** button.
- **Note**: If the monitoring cluster is already used by other clusters, this step can be skipped.

---

1. **Download Configurations**  
   Once the connection status is **GREEN** or **YELLOW**, the **Download** button becomes active. Click it to download the Elasticsearch configurations.  
   ![Download OnPrem Configurations](./img/add_new_cluster/AddNewClusterPageAfterTestOnPrem.jpg)

2. **Unpack the Configuration Files**
   - Extract **_ESConfigurationFiles.zip_** and copy the files to your monitoring cluster.
   - For multi-cluster setups, retain the same folder structure from the archive.

3. **Update Pipelines Configuration**
   - Copy the contents of the **_pipelines.yml_** file into the `pipelines.yml` file in your Monitoring Logstash configuration folder.
   - Update the paths in the Logstash configuration to match your folder structure.  
     ![Update Pipelines Configuration](./img/add_new_cluster/ChangeConfigPath.png)

4. **Restart Logstash (if needed)**
   - Restart Logstash if the `auto.reload` setting is not defined or enabled.

---

### **Congratulations – Your Elasticsearch Monitor is Ready to Use!**

- You can add additional clusters for monitoring by following the same process.

## Setting Up "Logstash Inject Configuration"

To monitor external Logstash instances, you need to add monitoring pipelines to each Logstash instance. Follow the steps below:

---

#### 1. Add Logstash Configurations

Define one or more Logstash instances in your setup.

![Add New Logstash](./img/add_new_cluster/AddNewLogstash.png)

- **Server Address**: Provide the unique host address of your Logstash server. This will be used as the folder name in the configuration files.
- **Logstash API**: Specify the Logstash monitoring API address. The default is **localhost:9600**, unless changed in the Logstash configuration.
- **Logstash Logs Folder**: Enter the full path to the Logstash log folder. For Linux systems, the default path is **/var/log/logstash**.

---

#### 2. Set Up Configuration Files

Once you have added one or more Logstash instances:

1. Download the configuration files.
2. Add the downloaded configuration files to each Logstash instance.
3. Include the new configuration paths in the **pipelines.yml** file.

![Download Logstash Configuration](./img/add_new_cluster/DownloadLogstashConfig.png)

Next, update the folder path to the Logstash configuration files in the **pipelines.yml** file:

![Update Pipelines Configuration Path](./img/add_new_cluster/ChangeConfigPathLS.png)

---

#### 3. Restart Logstash

Restart Logstash if the `auto.reload` option is not defined in your setup.

---


## **Congratulations! Your Monitor is Ready to Use!**

**You can add more clusters for monitoring similarly.**
