In the simplest case, the needed container images will be downloaded from Docker Hub automatically (when you make helm install, during the deployment phase, so you do not need to do anything explicitly). 

In case you need to build manually (for instance, you changed the code of the containers), please adapt and run the following commands from the command line both on the Edge node and Cloud node.
```bash
docker build -t aleskandro/video-server:cloud-vms \
      -f videomanagement/Dockerfile.production \
         videomanagement/
docker build -t aleskandro/video-server:cloud-vps \
      -f videprocessing/Dockerfile \ 
         videprocessing/ 
docker build -t aleskandro/video-server:cloud-gateway \
      -f deployment/docker/gateway/Dockerfile \
         deployment/docker/gateway
docker build -t aleskandro/video-server:edge-lb \
      -f deployment/docker/load-balancer/Dockerfile\
         deployment/docker/load-balancer/
```

Then push the images in your registry to make them available from your host (check the Docker documentation for this).