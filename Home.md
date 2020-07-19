#  Welcome to the RemoteDeviceAccessSAAS Application!

##  USECASES :
### usecase 1: Tenant on boarding:
    -Create/Edit/view of tenants who can use the application.
    -Create/Edit/View Users under tenant
    -Usage Analytics
    -Billing

### usecase 1: Authenticate user and authorization on remote Operations:
    -System shall allow only the Authorized users.
    -Assign/Remove the roles to User.
    -Grant/Revoke the access to Device.
    -Privilege On Device Operation(e.g User can access the device,but can not lunch few Applications like Facebook,Bank Apps,Whats Up etc  )

### usecase 2: Device Registration by tenant:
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

[High Level Design](https://github.com/baratamramprasad/ramprasad/wiki/HL-Design)

## Core-Components
* WebView
* DeviceRegistration
* ReadServer
* TenantMgmtService
* Cassandra
* RemoteDeviceHostService

## Alternate Designs Considered:
* Postgress vs Cassandra
* Openshift vs Kubernetis


## Scalability &Availability
* Every Service components mentioned above shall be scable to handle load and hence designed as Openshift POD to have seamless horizontal scaling and to have service availability.

## DevOps:
# Code checkin Git and trigger to build Application

[Jenkin use case](https://github.com/baratamramprasad/ramprasad/blob/master/DevOps/README.md)

# [Deployment To SaaS](https://github.com/baratamramprasad/ramprasad/tree/master/SAAS_DEPLOYMENT/README.md)

## TestAutomation:

## Simulation:

## SAAS Rollout Process




