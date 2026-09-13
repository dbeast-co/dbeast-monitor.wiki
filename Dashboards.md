# Dashboards overview

## Getting started

We use Grafana as a User Interface and our program is designed as an Application plugin, So, for start click the
application button on the left sidebar.
(To start, click the Application button)

### Clusters list dashboard

After you click the **_Application button -> Clusters list_**, the Cluster list dashboard opens.

![./img/dashboards/ClustersListWithExplanations.jpg](./img/dashboards/ClustersListWithExplanations.jpg)

The dashboard contains:

- Cluster name and UID
- Cluster status
- Cluster stats
- Delete cluster button
- Test cluster button
- Menu for the monitoring dashboards

### Monitor types

To open the Monitor menu, click the Monitor types button.

![./img/dashboards/ClustersListMonitorsMenuWithExplanations.jpg](./img/dashboards/ClustersListMonitorsMenuWithExplanations.jpg)

The Monitor menu contains the list of the links to the monitoring dashboards:

- [Elastic Stack monitoring](#elastic-stack-monitoring-dashboard) – The dashboard for the Stack stats overview, such as cluster
  health, Elasticsearch nodes stats, Logstash instances stats, etc.
- [Elasticsearch Index overview](#elasticsearch-index-overview) – The dashboard contains the List of the indices
  grouped by name pattern with stats, such as size, ingest rate, etc.
- [Elasticsearch Shards overview](#elasticsearch-shards-overview-dashboard) – The dashboard for the index analytics in the shard level, such as
  shard per node ingest/search etc.
- [Elasticsearch Ingest pipelines overview](#elasticsearch-ingest-pipelines-overview-dashboard) – The dashboard for the index analytics in the shard level, such as
  shard per node ingest/search etc.
- [Logstash overview](#logstash-overview-dashboard) – The dashboard contains Logstash instances stats overview, such
  as errors in the pipelines per instance or per pipeline, exceptions, etc.
- [Elasticsearch historical trends analytics](#elasticsearch-historical-trends-analytics-dashboard) – The dashboard for the cluster trends analytics, such as
  day ingest/search rates, cluster size, index patterns size, etc.
- ML Jobs Analytics – This dashboard contains the Machine Learning jobs stats, such as memory usage, ML nodes stats,
  etc.

## Elastic Stack monitoring dashboard

The “Cluster monitoring” dashboard is usable for general stack components overview.
Most of the dashboard panels receive the data in real-time from the cluster APIs.

![./img/dashboards/ElasticStackMonitoringDashboardMain.jpg](./img/dashboards/ElasticStackMonitoringDashboardMain.jpg)

The dashboard contains:
- [Cluster health](#elastic-stack-monitoring-dashboard)
- [Ingest and search rates](#ingest-and-search-rates)
- [Elasticsearch node stats](#elasticsearch-node-stats)
- [Logstash and Kibana instances stats](#logstash-and-kibana-instances-stats)
- [Shard’s allocation stats](#shards-allocation-stats)
- [Elasticsearch logs](#elasticsearch-logs)


### Ingest and search rates
This dashboard allows you to view the ingest and search rates based on the data shipped by the Monitoring Logstash.

![./img/dashboards/ClusterMonitoring-rates.jpg](./img/dashboards/ClusterMonitoring-rates.jpg)

### Elasticsearch node stats

This dashboard allows you to view the node stats grouped by the node role. If the node is assigned two or more roles,
this is displayed in multiple tables. This part of the dashboard receives the data directly from your node stats APIs.
From the Nodes stats panel, you can open a new [dashboard with the particular Node Analytics](#host-overview) by clicking on the
"Node name".


![./img/dashboards/ClusterMonitoring-nodes-stats.jpg](./img/dashboards/ClusterMonitoring-nodes-stats.jpg)

### Logstash and Kibana instances stats
This part of the dashboard allows you to view the Logstash and Kibana stats. The Logstash data is received from the
special pipelines placed in each Logstash. The Kibana stats is received directly from the Kibana monitoring API.
IMPORTANT! The dashboard does not support the Kibana version 8.0- because of the changes in the monitoring API.
From the Logstash panel, you can open a new dashboard with the particular Logstash instance Analytics by clicking on the
Instance name.

![./img/dashboards/ClusterMonitoring-LsAndKibana-nodes-stats.jpg](./img/dashboards/ClusterMonitoring-LsAndKibana.jpg)

### Shards allocation stats
This part of the dashboard allows you to view data allocation stats like data relocation and custom cluster settings.

![./img/dashboards/ClusterMonitoring-DataAllocation.jpg](./img/dashboards/ClusterMonitoring-DataAllocation.jpg)

### Elasticsearch logs
This part of the dashboard allows you to view the Elasticsearch logs.

![./img/dashboards/ClusterMonitoring-ElasticsearchLogs.jpg](./img/dashboards/ClusterMonitoring-ElasticsearchLogs.jpg)

## Host overview
The “Host overview” dashboard is a main dashboard for the Elasticsearch instance overview.

![./img/dashboards/HostOverviewDashboard.jpg](./img/dashboards/HostOverviewDashboard.jpg)

The dashboard contains:
- [Node stats](#node-stats)
- [Server level stats](#server-level-stats)
- [Node level stats](#node-level-stats)
- [Shard level stats](#shard-level-stats)
- [Elasticsearch logs](#elasticsearch-logs-1)

### Node stats
This part of the dashboard allows you to view the Node stats, like: Number of indices, number of shard, docs count, etc.

![./img/dashboards/HostOverviewDashboard.jpg](./img/dashboards/HostOverviewDashboard.jpg)


### Server level stats
This part of the dashboard allows you to view the Server level metrics, like: CPU and RAM utilization, network stat, diskIO, etc.

![./img/dashboards/HostOverviewDashboard-ServerLevel.jpg](./img/dashboards/HostOverviewDashboard-ServerLevel.jpg)

### Node level stats
This part of the dashboard allows you to view the Server level metrics, like: Ingest rate and latency, Heap usage, GC count etc.

![./img/dashboards/HostOverviewDashboard-NodeLevel.jpg](./img/dashboards/HostOverviewDashboard-NodeLevel.jpg)

### Shard level stats
This part of the dashboard allows you to view the Shards level metrics, like: Ingest rate, query latency, etc.

![./img/dashboards/HostOverviewDashboard-ShardsLevel.jpg](./img/dashboards/HostOverviewDashboard-ShardsLevel.jpg)


### Elasticsearch logs
This part of the dashboard allows you to view the Elasticsearch logs

![./img/dashboards/ClusterMonitoring-ElasticsearchLogs.jpg](./img/dashboards/ClusterMonitoring-ElasticsearchLogs.jpg)



## Elasticsearch index overview

This dashboard allows you to view information about the indices grouped by index pattern.
For example, if you have two indices, “foo-2023.01.01” and “foo-2023.01.02” you will see them as one index pattern
called “foo”. You can use this dashboard for the monitoring of the total size of the data inside the index pattern, the
current ingest and search rates, etc.

![./img/dashboards/ElasticsearchIndexPatternsOverview.jpg](./img/dashboards/ElasticsearchIndexPatternsOverview.jpg)

## Elasticsearch Shards overview dashboard

This dashboard allows you to view information about the shards of Elasticsearch, like Ingest/search rates and latencies.
This dashboard consists of two parts:
- Shards indexing stats
- Shards search stats

### Shards indexing stats

![./img/dashboards/ShardsOverviewIndexing.jpg](./img/dashboards/ShardsOverviewIndexing.jpg)

### Shards search stats

![./img/dashboards/ShardsOverviewSearch.jpg](./img/dashboards/ShardsOverviewSearch.jpg)

## Logstash overview dashboard

From the Logstash overview dashboard you can monitor all your Logstash instances. It includes CPU, RAM, total Income for
all Logstash nodes, and total outcome rates for all Logstash nodes. You can also see the pipeline exceptions and
recognize the errors in the pipeline filter plugins (you cannot see them in any other monitor).

![./img/dashboards/LosgtashOverview.jpg](./img/dashboards/LosgtashOverview.jpg)

This dashboard allows you to navigate to a specific Logstash node dashboard or to a specific pipeline dashboard.

## Logstash instance dashboard

From the Logstash instance dashboard you can monitor the Logstash instance metrics. It includes CPU, RAM, Income, and
outcome rates. You can also see the pipeline exceptions and recognize the errors in the pipeline filter plugins (you
cannot see them in any other monitor).

![./img/dashboards/LogstashNodeOverview.jpg](./img/dashboards/LogstashNodeOverview.jpg)

This dashboard allows you to navigate to a specific pipeline dashboard.

## Logstash pipeline dashboard

This dashboard provides you information about a particular Logstash pipeline. This dashboard allows you to analyze the
pipeline failures per plugin as well as estimate the pipeline optimal performance. 
 
![./img/dashboards/LogstashPipelineDashboard.jpg](./img/dashboards/LogstashPipelineDashboard.jpg)

## Elasticsearch historical trends analytics dashboard

This dashboard allows you to view the cluster trends analytics, such as day ingest/search rates, cluster size, etc.

![./img/dashboards/ElasticsearchHistoricalTrendsAnalyticsDashboard.jpg](./img/dashboards/ElasticsearchHistoricalTrendsAnalyticsDashboard.jpg)


Index patterns analytics such as index pattern size, index counts per day, etc.

![./img/dashboards/ElasticsearchHistoricalTrendsAnalyticsDashboard-2.jpg](./img/dashboards/ElasticsearchHistoricalTrendsAnalyticsDashboard-2.jpg)

## Elasticsearch ingest pipelines overview dashboard

This dashboard provides you information about the Elasticsearch ingest pipelines

![./img/dashboards/EsIngestPipelinesOverviewDashboard.jpg](./img/dashboards/EsIngestPipelinesOverviewDashboard.jpg)

## Elasticsearch ingest pipeline dashboard

This dashboard provides you information about a particular Elasticsearch ingest pipeline

![./img/dashboards/EsIngestPipelineDashboard.jpg](./img/dashboards/EsIngestPipelineDashboard.jpg)


    
