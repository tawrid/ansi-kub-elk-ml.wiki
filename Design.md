## Background

In order to analyse, process, learn as well as predict out of the astronomical data we require the capability to deploy various models. Very often, these models are required to be developed at local or pre-production machines as well as later deployed to production environment. Model used in certain project may not necessarily be fit for the next one. Therefore, an automated deployment project is necessity for this purpose and for various needs of different organisations.


# Introduction

This project addresses the issue of deployment automation. You are capable of deploying and un-deploying the entire architecture via automation. In order to do that Ansible is used to deploy the Kubernetes master and relevant workers. 

# Design 

Rapid solution development and deployment automation are the essential necessities for any startup or freelancer. This project shows how to do that and to run these in a scalable way.

Our deployment is going to be completed in three steps:

1. Provision Master
2. Provision Workers
3. Test

![Provisioning Steps](https://github.com/tawrid/ansi-kub-elk-ml/blob/master/Automation%20-%20Deployment_Workflow.png)
**Image: Provisioning Steps**

At high level, Master will include Kubernetes binaries as well as relevant packages.
Whereas workers are categorized in these following container types:

* Application
* Infrastructure
* Data Analytics
* Machine Learning
* Sensors

![Master-Workers High Level](https://github.com/tawrid/ansi-kub-elk-ml/blob/master/Automation%20-%20Master_Worker.png)
**Image: Master-Workers High Level**

Details features of the workers are below:

* Application: Includes Web Application Firewall (WAF), Client Framework, Server Framework and Database components
* Infrastructure: Includes Monitoring component(s)
* Data Analytics: Includes Log Forwarder, Log Processor and Log Display UI components
* Machine Learning: Includes Log statistics and algorithm runner related components
* Sensors: Various IoT devices

![Workers Stacks Abstract](https://github.com/tawrid/ansi-kub-elk-ml/blob/master/Automation%20-%20Deployment_Stacks.png)
**Image: Workers Stacks Abstract**

Now in our project we have used the following pods:

* Application: ModSecurity, Angular, Ruby+NGINX and Postgres
* Infrastructure: Zabbix
* Data Analytics: Filebeat, LogStash, Elastic Search and Kibana
* Machine Learning: Python3, Numpy and Streamlit
* Sensors: Telescope: Optical and Radio

![Implementation Pods](https://github.com/tawrid/ansi-kub-elk-ml/blob/master/Automation.png)
 **Image: Pods Implementation**







