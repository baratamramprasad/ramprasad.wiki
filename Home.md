#  Welcome to the RemoteDeviceAccessSAAS Application!

##  USECASES :
#### usecase 1: Tenant on boarding:
    -Create/Edit/view of tenants who can use the application.
    -Create/Edit/View Users under tenant
    
#### usecase 1: Authenticate user and authorization on remote Operations:
    -System shall allow only the Authorized users.
    -Assign/Remove the roles to User.
    -Grant/Revoke the access to Device.
    -Privilege On Device Operation(e.g User can access the device,but can not lunch few Applications like Facebook,Bank Apps,Whats Up etc  )

#### usecase 2: Device Registration :
     - Registrar the Device. Authenticate the Device by other means of SMS/Email.
     - Re-Authentication mechanism shall be provided to handle cases where Device is factory reset/IP change or etc.
     - IP Address of Device after registration shall be updated in system on every change.
     - provide the guide lines on installation of DeviceHostService based on Device type.
     - Multiple Users from same or different tenants can also registrar same device.

### usecase 3: Access the Device through the WebView by User:
     -List the all registered devices.
     -Access the device
     -Actions On Device(Remote Operations)


### usecase 3: Access the Device through the WebView by User when IP address of device changes or WIFI network changes:
     -List the all registered devices.
     -Access the device
     -Actions On Device(Remote Operations)


## Constraints 
* User(s) of One tenant can not view the devices of another tenants.Visibility or access of devices are completely within Tenant.It is done with considerations on security.
* One Device can be accessed by one user at any time.

## Assumptions 
* Maximum of 100 tenants
* Each tenant can have max of 100 user
* Each user can have on average 5 devices.

## Scope:
The following features/functionalities are not under the scope
* Remoting by Power shell
* Remote terminal by SH for Linux systems
* lunching of Application with out Preview Screen.
* Analytics
* Billing of tenants
* Telemetry
* Assign the device control to another user so that Other user can control the device.
* Device activation by SMS/Email from user is not considered now.

## High Level Design
* The Solution based on the RFB protocols for enabling the accessing the Device from Remote.To enable this, Host service,called as RemoteDeviceHostService shall be run in Device that to be accessed remotely.But the design is not restricted to RFB only,can be extended to include other mechanisms to enable the remoting. There are following various mechanisms to enable the remoting.
* [SPARK WITH HDFS](https://logz.io/blog/hadoop-vs-spark/)
* [Deployment Plan](https://databricks.com/blog/2014/01/21/spark-and-hadoop.html)
* Power shell remoting for windows
* SH for Linux based system

#### Core-Components
The following components are  Micro-service that are deployed as Openshift Container or POD.Each of the below service can be run as Docker and/or openshift container.
* [WebView](https://github.com/baratamramprasad/ramprasad/blob/master/Microservices/webview)
* [DeviceRegistration](https://github.com/baratamramprasad/ramprasad/tree/master/Microservices/DeviceRegistration)
* [ReadServer](https://github.com/baratamramprasad/ramprasad/tree/master/Microservices/ReadServer)
* [TenantMgmtService](https://github.com/baratamramprasad/ramprasad/tree/master/Microservices/Platform/TenantMgmtService)
* [Cassandra](https://github.com/baratamramprasad/ramprasad/tree/master/Microservices/Platform/Cassandra)

Cassandra,Kafka and TennatMgmtService are grouped under [Platform](https://github.com/baratamramprasad/ramprasad/tree/master/Microservices/Platform) Services.

The following service shall be designed to run on Android, IPhone,Windows or mac-OS.
* [RemoteDeviceHostService](https://github.com/baratamramprasad/ramprasad/tree/master/RemoteDeviceHostService)
## USE Case Realizations
* [Scenario 1- User lunches the remote view](https://viewer.diagrams.net/?title=User%20Access%20the%20Device_Scenario.drawio#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbaratamramprasad%2Framprasad%2Fmaster%2FArchitecture%2520Documents%2FUser%2520Access%2520the%2520Device_Scenario.drawio)
* [Scenario 2 Device registration]()TBD

#### [High Level Design](https://github.com/baratamramprasad/ramprasad/wiki/HL-Design)

## Alternate Designs Considered:
* Postgress vs Cassandra
   -Postgress is good enough to store about the data for more than 100M devices.But to have high availability of this service, we shall need to have primary and standby postgress service.we shall need to implement the monitoring service to switch over on failures.
   -On the other hand, Cassandra cluster is simple and with minimum 3 nodes, we can get high availability.Also CSQL(Cassandra SQL) is quite similar to SQL and learning curve is shorter for classic RDBMS developers.
* Openshift vs Kubernetis
   -Both are good enough for SaaS deployement.But Open shift is easy to learn and based on kubernetis with its enhanced UI.Undersground technology is same.Both are fine.Both are equallyIy looks good.I prefer openshift for its easy UI.
 
* SpringBoot vs Dropwizard
  -Both are equally good.Dropwizard is very lighter and having lesser foot print.But I prefer Spring Boot for its seamless integration with third party S/w and it provides good unit test frameworks.Being simple to implement the JUNIT, Developer life will be easy to have it.

* Auntentication and Authorization:
[OAuth2 vs SAML vs openid](https://spin.atomicobject.com/2016/05/30/openid-oauth-saml/)
* Akka clustering vs clustering through K8S service discovery model
I preferred the k8s based service discovery which is very easy to use.
## Scalability & Availability
* Every Service components mentioned above shall be scalable to handle load and hence designed as Open shift POD to have seamless horizontal scaling and to have service availability.I have added scafolding for DeviceRegistration Microservice based on Spring Boot.
#### Note: The ** WebView ** is key component to handle the maximum load and needs to be bench-marked before other services.

## DevOps:
#### Code check in Git and trigger to build Application
The Jenkins Pipeline shall be defined to handle below scenario.

[Jenkin use case](https://github.com/baratamramprasad/ramprasad/blob/master/DevOps)

#### [Deployment To SaaS](https://github.com/baratamramprasad/ramprasad/tree/master/SAAS_DEPLOYMENT)
#### [Container/POD Integration with hawkular for viewing CPU/Memery metrics](https://www.hawkular.org/docs/rest/rest-metrics.html)
#### [Probe Integration](https://docs.openshift.com/enterprise/3.1/dev_guide/application_health.html)

## [TestAutomation:](https://github.com/baratamramprasad/ramprasad/tree/master/TestAutomation)

#### Performance Testing
* Every Microservice shall be tested and bench marked for latency(response of request,time to process kafka topic etc),throughput(number of requests per min,Number of kafka messages per min) and load handling(number of user and devices for given memory and CPU configuration)
## Simulation:
 As business expands and team expands,we shall need to have invest on Simulation to save cost on buying the read Devices.The need of the actual Devices will increasingly expanded as more teams(including QA) will work in parallel in multiple features.In that case Simulation will not only save the cost,but also make easy to deploy and run Automation Suite.
* VM with windows can be used without much effort.
* Android Software Development for Android Phones

## SAAS Roll out Process
The following practice is initially laid out,but it shall needs to be improves continuously  based on learning from the ongoing/future releases.
* [Best Practices for Git Branching Strategies](https://viewer.diagrams.net/?title=GitBranching-Strategies.drawio#R7VpRb%2BI4EP41PLZK7ATCYwvbXWlvtdd2pZPuzSQTsOrEyDEF%2BuvPThxIbNqliNBbisRDMrFnYn%2FfZ48n9PAoW30VZD77wRNgPeQlqx4e9xDyA4R6%2Bucl68oy8HFlmAqamEZbwyN9AWP0jHVBEyhaDSXnTNJ52xjzPIdYtmxECL5sN0s5a0edkyk4hseYMNf6D03krLJGaLC1fwM6ndWR%2Ff6wepKRurEZSTEjCV82TPhLD48E57K6ylYjYHry6nmp%2Bt298nTzYgJyuU%2BHJ3I%2Fxt%2F%2FfXgJs%2Fvnr5RmMEdXxsszYQszYPOycl3PgHrvub5MGaxu9Iz28C3kibkcx4wUBY2VcSYzpgy%2BukwpYyPOuChd4CSEKAmUvZCCP0HjSYQmuN9XT6qwkDhobIfnbyZNsQ14BlKsVZPlFpbQTPWsgUhtE8CIpM9t98SwY7pxt4nwN6cqMPIMkyPjxtA48NoOCr4QMZg%2BTRDedtMfWH4kEVOQjh812WTdaDbXDYq93xYPWtRQF5XD%2Bq4xn1tTSZ93UAl1QyX1vBbeYFDdm1UivA6GLtfSKIY43sW1SRQGig3%2Ff64N2%2BhFB3LNDy2y4W7IZsep7ztlGz7NwkUgSneSqR9HMEn%2FADJZS4Fvrzj7sgnhtqMQdcMmO44fnYBNwYVNh7HJXlL2ZRO2UA78btiEkfXCwQnYFF7YtB%2BbbHQC7zhpVTDcj03HArx%2FAXw%2FwJ1NxJb9gYCHUXhSwAcnAfwMUlk7Nzw4mR20%2FWB0WsAjB%2FAfpJAglO3xlwCSOfhLWMk2um0Uc56DBbkxEUanuaaIglBFwLfPICSNCbsxDzKaJDrM7XJGJTzOSaxjLgWZK5vgizwBPRavvJMKPq57Dbd80Q5h9V7GmA5XFqT14bLJqE35pkkpO2FssqeF13vBGTrg3KkheHdA5EKAhkh%2BLog25Yladd5HQ1QHa2KEPjVGzsr44TLy3WLgAzAgxWeEx9pvNjWZj0PHrXiMYc74GjIoN8olLZ1MNFqJnmPkpYJn1R7%2BNop1rpJz%2BdqENxCekPhpWgLwcyEZ1WiW9oSIp5%2BqF5V60rxrLzySUuxkr%2B9iEe2AwrdPE8fDwq0X3HGdC4Aa6Lpc1qpVbdRa4m4FyeOZBVWsEJGKyRu0qsTi%2BteMFlZTARMFo24a81yqiV%2FwRcHK43CurSStMpL7Gz2AYssD6vADmMrpROlL8m3QP4wZ2Fbpjn3O35XddijTy%2BF%2Fz6OB%2FY3i0JOBXUpyHHV8NPDdw%2BBDKVSt%2FaakHR5obP4iE2BtqPffGQUU9IVMSn963zPVMOU8vO2F47dEZr6Xms69jSCa9HiD4K9K0rsOMGrh4R%2BFLVf1d9X1Tgc8TQvoBt5LcecwQR9c2%2FltkahrQbuH%2FY2g0zMUdP83gkYhxl0oGgen0jByT58XDe%2B1KYfH2pRtRx1rGO06y57vptz4Q9Gn2JRr%2FV4E%2FU5Bo2N9sHUcdS1ot%2Fxx1oJG5yJodbv9j2PVfPtPUfzlPw%3D%3D)





