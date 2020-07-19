#  Welcome to the RemoteDeviceAccessSAAS Application!

##  USECASES :
#### usecase 1: Tenant on boarding:
    -Create/Edit/view of tenants who can use the application.
    -Create/Edit/View Users under tenant
    -Usage Analytics
    -Billing

#### usecase 1: Authenticate user and authorization on remote Operations:
    -System shall allow only the Authorized users.
    -Assign/Remove the roles to User.
    -Grant/Revoke the access to Device.
    -Privilege On Device Operation(e.g User can access the device,but can not lunch few Applications like Facebook,Bank Apps,Whats Up etc  )

#### usecase 2: Device Registration by tenant:
     - Registrar the Device.
     - Assign the device control to another user
     - provide the guide lines on installation of DeviceHostService based on Device type.

### usecase 3: Access the Device through the WebView by User:
     -List the all registered devices.
     -Access the device
     -Actions On Device(Remote Operations)
## Constraints 
 User(s) of One tenant can not view the devices of another tenants.Visibility or access of devices are completely within Tenant.It is done with considerations on security.

## Assumptions 
* Maximum of 100 tenants
* Each tenant can have max of 100 user
* Each user can have on average 5 devices.

## Scope:
The following features/functionalities are not under the scope
* Remoting by Powershell
* Remote terminal by SH for Linux systems
* lunching of Application with out Preview Screen.

## High Level Design
* The Solution based on the RFB protocols for enabling the accessing the Device by Remote.To enable this, Host service,called as RemoteDeviceHostService shall be run in Device that to be accessed remotely.But the design is not restricted to RFB only,can be extended to include other mechanisms to enable the remoting. There are following various mechanisms to enable the remoting.
* [RFB protocols](https://en.wikipedia.org/wiki/RFB_protocol)
* Power shell remoting for windows
* SH for Linux based system

#### Core-Components
The following components are  Micro-service that are deployed as Openshift Container or POD.Each of the below service can be run as Docker and/or openshift container.
* WebView
* DeviceRegistration
* ReadServer
* TenantMgmtService
* Cassandra

The following service shall be designed to run on Android, IPhone,Windows or mac-OS.
* [RemoteDeviceHostService](https://github.com/baratamramprasad/ramprasad/blob/master/HostRemotingService/README.md)

#### [High Level Design](https://github.com/baratamramprasad/ramprasad/wiki/HL-Design)
## Alternate Designs Considered:
* Postgress vs Cassandra
   Postgress is good enough to store about the data for more than 100M devices.But to have high availability of this service, we shall need to have primary and standby postgress service.we shall need to implement the monitoring service to switch over on failures.
   On the other hand, Cassandra cluster is simple and with minimum 3 nodes, we can get high availability.Also CSQL(Cassandra SQL) is quite similar to SQL and learning curve is shorter for classic RDBMS developers.
* Openshift vs Kubernetis
   Both are good enough for SaaS deployement.But Open shift is easy to learn and based on kubernetis with its enhanced UI.Undersground technology is same.Both are fine.Both are equallyIy looks good.I prefer openshift for its easy UI.
 
* SpringBoot vs Dropwizard
  Both are equally good.Dropwizard is very lighter and having lesser foot print.But I prefer Spring Boot for its seamless integration with third party S/w and it provides good unit test frameworks.Being simple to implement the JUNIT, Developer life will be easy to have it.

## Scalability & Availability
* Every Service components mentioned above shall be scalable to handle load and hence designed as Open shift POD to have seamless horizontal scaling and to have service availability.I have added scafolding for DeviceRegistration Microservice based on Spring Boot.
#### Note: The ** WebView ** is key component to handle the maximum load and needs to be Benchmarked before other services.

## DevOps:
#### Code checkin Git and trigger to build Application
The Jenkin Pipeline shall be defined to handle below scenario.

[Jenkin use case](https://github.com/baratamramprasad/ramprasad/blob/master/DevOps/README.md)

#### [Deployment To SaaS](https://github.com/baratamramprasad/ramprasad/tree/master/SAAS_DEPLOYMENT/README.md)

## TestAutomation:

## Simulation:
 As business expands and team expands,we shall need to have invest on Simulation to save cost on buying the read Devices.The need of the actual Devices will increasingly expanded as more teams(including QA) will work in parallel in multiple features.In that case Simulation will not only save the cost,but also make easy to deploy and run Automation Suite.
* VM with windows can be used without much effort.
* Android Software Development for Android Phones

## SAAS Roll out Process
The following practice is initially laid out,but it shall needs to be improves continuously  based on learning from the ongoing/future releases.
* [Best Practices for Git Branching Strategies]()





