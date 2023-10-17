
Dashboards overview
Getting started

As said above, we use Grafana as a User Interface and our program is designed as an Application plugin, So, for start click the application button on the left sidebar.
(To start, click the Application button)

Clusters list dashboard
After you click the Application button, the Cluster list dashboard opens.

The dashboard contains:
•	Cluster name and UID
•	Cluster status
•	Cluster stats
•	Delete cluster button
•	Test cluster button
•	Menu for the monitoring dashboards

Monitor types
To open the Monitor menu, click the Monitor types button.

The Monitor menu contains the list of the links to the monitoring dashboards:
•	Cluster monitoring – The dashboard for the Stack stats overview, such as cluster health, Elasticsearch nodes stats, Logstash instances stats, etc.
•	Index patterns overview – The dashboard contains the List of the indices grouped by name pattern with stats, such as size, ingest rate, etc.
•	Shards overview – The dashboard for the index analytics in the shard level, such as shard per node ingest/search etc.
•	Logstash overview – The dashboard contains Logstash instances stats overview, such as errors in the pipelines per instance or per pipeline, exceptions, etc.
•	ML Jobs Analytics – This dashboard contains the Machine Learning jobs stats, such as memory usage, ML nodes stats, etc.
Dashboard Name	Dashboard Elements	Usage Examples
Cluster monitoring	Stack stats overview	Cluster health, Elasticsearch nodes stats, Logstash instances stats, etc.
Index patterns overview	List of the indices grouped by name pattern	size, ingest rate, etc.
Shard overview	Index analytics in the shard level	shard per node ingest/search etc.
Logstash overview	Logstash instances stats overview	errors in the pipelines per instance or per pipeline, exceptions, etc.
ML Jobs Analytics	The Machine Learning jobs stats	Memory usage, ML nodes stats, etc.

Cluster monitoring dashboard
The “Cluster monitoring” dashboard is usable for general stack components overview.
Most of the dashboard panels receive the data in real-time from the cluster APIs.

The dashboard contains:
•	Cluster health
•	Ingest and search rates
•	Elasticsearch node stats
•	Logstash and Kibana instances stats
•	Shard’s allocation stats

Ingest and search rates
This dashboard allows you to view the ingest and search rates based on the data shipped by the Monitoring Logstash.


Elasticsearch node stats
This dashboard allows you to view the node stats grouped by the node role. If the node is assigned two or more roles, this is displayed in multiple tables. This part of the dashboard receives the data directly from your node stats APIs.


Logstash and Kibana instances stats
This part of the dashboard allows you to view the Logstash and Kibana stats. The Logstash data is received from the special pipelines placed in each Logstash. The Kibana stats is received directly from the Kibana monitoring API.
IMPORTANT! The dashboard does not support the Kibana version 8.0- because of the changes in the monitoring API.
From the Logstash panel, you can open a new dashboard with the particular Logstash instance Analytics by clicking on the Instance name.

Elasticsearch index patterns overview
This dashboard allows you to view information about the indices grouped by index pattern.
For example, if you have two indices, “foo-2023.01.01” and “foo-2023.01.02” you will see them as one index pattern called “foo”. You can use this dashboard for the monitoring of the total size of the data inside the index pattern, the current ingest and search rates, etc.
 
 
Shards overview dashboard
This dashboard allows you to view information about the shards of Elasticsearch, like Ingest/search rates and latencies.
This dashboard consists of two parts:
•	Shards indexing stats
•	Shards search stats
Shards indexing stats


Shards search stats



Logstash overview dashboard
From the Logstash overview dashboard you can monitor all your Logstash instances. It includes CPU, RAM, total Income for all Logstash nodes, and total outcome rates for all Logstash nodes. You can also see the pipeline exceptions and recognize the errors in the pipeline filter plugins (you cannot see them in any other monitor).


This dashboard allows you to navigate to  a specific Logstash node dashboard or to a specific pipeline dashboard.

Logstash instance dashboard
From the Logstash instance dashboard you can monitor the Logstash instance metrics. It includes CPU, RAM, Income, and outcome rates. You can also see the pipeline exceptions and recognize the errors in the pipeline filter plugins (you cannot see them in any other monitor).


This dashboard allows you to navigate to a specific pipeline dashboard.

Logstash pipeline dashboard
This dashboard provides you information about a particular Logstash pipeline. This dashboard allows you to analyze the pipeline failures per plugin as well as estimate the pipeline optimal performance. 
 

    