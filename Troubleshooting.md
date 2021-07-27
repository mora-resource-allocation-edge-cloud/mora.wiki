# Hostname not found
When you send a GET request from the client via postman, you get an error `getaddrinfo enotfound`.

This is a DNS resolution problem. Follow the instructions on [this section.](https://github.com/mora-resource-allocation-edge-cloud/mora/wiki/1.Home#vm-accessibility-from-the-client) adding the correct IP address corresponding to the host name.

#### Find the hostnames
Be sure you know the correct host name of the cloud node. If someone else deployed the cloud node, ask to him. If you deployed the cloud node yourself, go to the shell of the Cloud node, and run
    `kubectl get ingress`
In the results, the host name is under `expose-proxy`.

In a similar way, you can get the hostname of your edge node: go to the shell of the Edge node, and run
    `kubectl get ingress`
In the results, the host name is under `expose-lb`.

#### Check the connectivity from the client

Check the connectivity between the client and with the cloud, sending a GET request to `http://<cloud_host_name>/` via Postman. You should receive a reply (it can be 404 Page not found, no worries). 
If you do not get any answer, be sure you [follow this steps](https://github.com/mora-resource-allocation-edge-cloud/mora/wiki/1.Home#vm-accessibility-from-the-client).

Check the connectivity between the client and with the edge, sending a GET request to `http://<edge_host_name>/` via Postman. You should receive a reply (it can be 404 Page not found, no worries). You should also see that Postman sends two GET requests. Indeed, the first GET request is toward the edge, the edge replies with a REDIRECT toward the cloud, and Postman sends a new GET request to the Cloud. 
If you do not get any answer, it may be a DNS problem (see below)


#### Verify DNS configuration
The problem may persist, even if you have connectivity between the client and the cloud, and between the client and the edge. In this case, follow the steps below

Verify that, in the edge node, the value of the cloud node host name is correct. To do so, check the following:
When you [installed](https://github.com/mora-resource-allocation-edge-cloud/mora/wiki/2.Edge-deployment#installation) the application on the edge node, you have used `-f <name_of_variant>`. Check that the value contained in the file `deployment/variants/<name_of_variant>.yml` is the correct cloud host name.