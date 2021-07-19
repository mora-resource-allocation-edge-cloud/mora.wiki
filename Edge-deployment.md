After you deploy the cloud version in some node, you can also deploy the edge version in some other node.

# Set up run ( Edge clusters)
We will now explain how to set up a simple distributed video service, as in the figure [@zazim13] We will have a virtual machine (VM) hosting a Kubernates cluster with the edge variant inside.
The client will be a separated machine, i.e., your laptop.

Req: 

- 

### Deployment with minikube

In the edge Virtual Machine (VM)
Clone the project first see section Clone. 
Then do the following
```bash
    cd deployment/
```
1. Check for values in configuration files. 
   * In vp-cloud/values.yaml:
        * isCloud: "false"
        * isOpenShift: false

2. Install the application using helm 
##### Installation
Installing cache variant
From deployment directory this command will deploy the cache variant. 
```bash
helm install vp-cloud -f variants/values.cache-variant.yaml --generate-name --disable-openapi-validation
```
Then you can solve the  [ VM accessibility from the client](https://github.com/mora-resource-allocation-edge-cloud/mora/wiki#vm-accessibility-from-the-client)

# Management of requests between the cloud and the edge

In order to allow users to reach the Cloud or the Edge transparently (i.e., without giving him any knowledge of the actual uris to use), a
principle similar to the one offered by the Netflix OpenConnect appliances is used. A Load balancer at the Edge is able to redirect the users
to the internal (at the edge) micro-service or the Cloud service by setting parameters as the maximum number of concurrent users that can be served by the Edge.

## Requests forwarding

## DNS resolution



