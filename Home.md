#MODAClouds AutoscalingReasoner 

MODAClouds AutoscalingReasoner is a tool for multi-Clouds applications runtime adaptation. 
the adaptation mechanism put in place by autoscalingreasoner is achieved by means of an auto-scaling policy.
This policy basically aims at identifying the optimal number of virtual machines necessary to satisfy the QoS (quality of service) requirements of a multi-Cloud application. 
In this context, the QoS requirements of an application are expressed in terms of constraints on its maximum response time.

AutoscalingReasoner is able to guarantee at runtime the pledged QoS levels by identifying and enacting suitable auto-scaling action, over a fine grained timescale, within a open-loop control approach. 
The autoscaling policy is based on the solution of an optimization problem that determines the optimimal resource allocation plan suitable to serve the incoming expected workload while fulfilling the specified QoS requirements.
AutoscalingReasoner employ the so-called Receding Horizon Control paradigm. It optimizes resources allocation over a finite time window at a fine grained scale (e.g., 5-10 minutes); this process generates a set of scaling actions to be enforced in order to obtain a satisfactory QoS during the time window, yet only the adaptations for the first time step are executed. The process is then repeated considering the subsequent time step as the beginning of a new time window. 

AutoscalingReasoner realizes the process of quality assurance at runtime as well as the tool [SPACE 4Clouds] (https://github.com/deib-polimi/modaclouds-space4cloud) realizes it at design time. These two tools together integrated within the MODAClouds platform basically constitute a DevOps  environment for the development of quality-aware multi-Clouds applications.

The tool has been developed in the context of the [MODAClouds project] (http://www.modaclouds.eu) as the component in charge to realize the self-adaptation within the MODAClouds Runtime Platform. 

# How it works?

The input of AutoscalingReasoner is an high level model of the application outputs by the design time environment, in particular by SPACE 4Clouds. Skipping some details, this input model is compliant to the meta-model represented in the following diagram:

![AutoscalingReasoner model](https://github.com/deib-polimi/modaclouds-autoscalingReasoner/blob/master/images/runtimeModel.png).

A **Web Service Container** is basically a set of co-located **Service**, or an application tier. Each service is modelled with a simplified performance model, which includes an M/G/1 queue in tandem with a delay center. Performance characteristic of a **Service**, required in order to perform the optimization, are then the **demand** and **delay** exhibit by the **Service**, but also a set of **Workload Prediction**, one for each timestep in the timewindow considered in the receding horizon control. 
Each **Web Service Container** is hosted on an associated **VM Type**, mainly characterized by a capacity and a cost profile. During the runtime this model is enriched with live information such as the VM cluster serving at each time a given **WebServiceContainer**. The performance parameters of each **Service** are also continuously updated at runtime in order to properly reflect the real performance of the application.

To this aim AutoscalingReasoner exploits [Tower 4Clouds] (https://github.com/deib-polimi/tower4clouds/) monitoring framework. Tower 4Clouds is able to provide a number of monitoring metrics and provides also a specific module for doing different types of statistical analysis on the monitoring metrics. This module, named [Statistical Data Anlyzer] (https://github.com/imperial-modaclouds/modaclouds-sda) is able to estimated among the other the resource demand of a service and to predict the future value of a metric usign different predictive models, like AR, ARMA or ARIMA.

At each timestep AutoscalingReasoner updates the optimization model with fresh data coming from Tower 4Clouds and with information regarding the running VM clusters, such as the number of VMs running in each cluster. Then it run the optimization for each future timestep considered in the time window. From the optimization solution a number of autoscaling actions for each managed **Web Service Container** is derived. These actions are finally enforced using [CloudML] (https://github.com/SINTEF-9012/cloudml/) as an interface for managing the Clouds infrastructure.

A short tutorial on AutoscalingReasoner can be found [[here|AutoscalingReasoner tutorial]].
