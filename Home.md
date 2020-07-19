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
1. 

## Scope:


## High Level Design
* The Solution based on the RFB protocols for enabling the accessing the Device by Remote.To enable this, Host service,called as RemoteDeviceHostService shall be run in Device that to be accessed remotely.But the design is not restricted to RFB only,can be extended to include other mechanisms to enable the remoting. There are following various mechanisms to enable the remoting.
* [RFB protocols](https://en.wikipedia.org/wiki/RFB_protocol)
* Poweshell remoting for windows
* SH for Linux based system

#### Core-Components
The following components are  Microservice that are deployed as Opensift Container or POD.Each of the below service can be run as Docker and/or openshift container.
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
* Openshift vs Kubernetis


## Scalability & Availability
* Every Service components mentioned above shall be scalable to handle load and hence designed as Open shift POD to have seamless horizontal scaling and to have service availability.

## DevOps:
#### Code checkin Git and trigger to build Application
The Jenkin Pipeline shall be defined to handle below scenario.

[Jenkin use case](https://github.com/baratamramprasad/ramprasad/blob/master/DevOps/README.md)

#### [Deployment To SaaS](https://github.com/baratamramprasad/ramprasad/tree/master/SAAS_DEPLOYMENT/README.md)

## TestAutomation:

## Simulation:

## SAAS Rollout Process




