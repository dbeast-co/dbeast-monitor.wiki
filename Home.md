[![version: 2.0.0](https://img.shields.io/badge/version-2.0.0-green?style=flat-square)](https://github.com/dbeast-co/dbeast-monitor/releases/latest)
&nbsp;&nbsp;&nbsp;  [![docs](https://img.shields.io/badge/docs-latest-blue?style=flat-square)](https://github.com/dbeast-co/dbeast-monitor/wiki)

[![elastic stack support](https://img.shields.io/badge/contact%20us-support@dbeast.co-blue?style=plastic)](mailto:support@dbeast.co?subject=Elastic%20Stack%20Support%20Request)
&nbsp;&nbsp;&nbsp; [![sponsorship](https://img.shields.io/badge/sposorship-red?style=plastic)](https://github.com/sponsors/dbeast-co?frequency=recurring&sponsor=dbeast-co)

---
## Overview
Welcome to the DBeast Monitor for Elastic Stack – a powerful open-source plugin for Grafana!

Our plugin provides a powerful UI for monitoring, analyzing, and optimizing of your Elastic Stack components - Elasticsearch, Logstash, and Kibana. This application supports the monitoring of one or more clusters. Most of the data used for the analytics is delivered by Beats and Logstash and stored in Elasticsearch. You can use your production Elasticsearch cluster as the data storage, but we strongly recommend using a dedicated monitoring cluster.

## Documentation
This wiki contains additional and more in-depth information on some topics. See the sidebar for listing of all available pages.

## Container versions

- [Helm repository](https://github.com/dbeast-co/dbeast-monitor-helm)

## Key features
DBeast monitor supports monitoring for multiple clusters. Right now, for each cluster, we have the following monitoring options:
1. Elastic stack monitoring
2. Host overview monitoring
3. Logstash overview monitoring
4. Logstash instance monitoring
5. Logstash pipeline monitoring
6. Elasticsearch ingest pipelines overview monitoring
7. Elasticsearch ingest pipeline monitoring
8. Index patterns and Indices overview monitoring
9. Index pattern monitoring
10. Elasticsearch tasks monitoring
11. Index monitoring
12. Shards level monitoring
13. Machine Learning Jobs monitoring

##  Why call it a platform?
We use every effort to develop the utmost flexible solution for adding your own customized dashboards based on the existing or additional data.

## Architecture
![./img/overview/Architecture.jpg](./img/overview/Architecture.jpg)

1.	Monitored Elastic Stack – Contains all the components of the cluster for monitoring. Right now, we are monitoring the Elasticsearch, Logstash, and Kibana. The Dbeast monitor is a multi-cluster system, therefore you can have more than one Monitored cluster connected to the system.
2.	Monitoring cluster – Dedicated cluster for storing the required data. You can use your monitored cluster also as a monitoring cluster; therefore, this component is not mandatory but strongly recommended.
3.	Grafana – Visualization UI application – This is the place for all analytics dashboards.
## Requirements
- Grafana 9.5+
- Logstash 8.8+
- Elasticsearch 8+


