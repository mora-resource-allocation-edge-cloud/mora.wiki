In order to test your video service application you can use this load generator coupled with a metric collector.


The load generator is a go application that will ask periodically to a dash.js client to read a video. By default the time between 2 requests follows an exponential law.  
The dash.js client will read the video and use an API to post these metrics in a database. 
[TODO illustration]


# Docker environments

## Metrics collector

### docker-compose.prod.yml

/metrics-collector contains a docker-compose.prod.yml file to be run in order to get:

1. a Mongo database to store metrics
2. The API to be used by the video client to reach the mongo storage and ask for saving the metrics
3. The HTML/JS client to play videos (as a user or by the load generator capabilities)

#### Running

```bash
    docker-compose -f docker-compose.prod.yml up -d
```

```
   IMAGE                               COMMAND                  PORTS                      NAMES
   aleskandro/mora-dash-client         "/docker-entrypoint.…"   0.0.0.0:8880->80/tcp       vmc_nginx-dash-client_1
   mongo                               "docker-entrypoint.s…"   0.0.0.0:27017->27017/tcp   vmc_mongo_1
   aleskandro/mora-metrics-collector   "./service"              0.0.0.0:8080->8080/tcp     vmc_collector_1
```

### docker-compose.yml

The file docker-compose.yml is useful for development purposes. 

It will build the containers and will use volumes to mount the code within them. 

For the Golang micro-service it will also generate the swagger documentation and support live-reloading when code changes.


## Load Generator



The code is written in Go and its configuration can be provided as environment variables written in the file `load-generator/conf/env.go`. Here is an example of such a file

```go
var (
	ServiceUrl          = getEnvString("SERVICE_URL", "http://edge-vp-1.master.particles.dieei.unict.it")
	ZipfS               = getEnvFloat64("ZIPF_S", 1.01)
	ZipfV               = getEnvFloat64("ZIPF_V", 1)
	ExpLambda           = getEnvFloat64("EXP_AVG", 0.1) // Average requests per second
	PostMetricsEndPoint = getEnvString("POST_METRICS_ENDPOINT",
		"http://video-metrics-collector.zion.alessandrodistefano.eu:8080/v1/video-reproduction")
	ClientUrl 			= getEnvString("CLIENT_URL",
		"http://video-metrics-collector.zion.alessandrodistefano.eu:8880/samples/dash-if-reference-player-api-metrics-push/index.html")
	MaxExecutionTime     = getEnvInt64("MAX_TIME_PER_REQUEST", 900)
	MaxExposedPorts 	= getEnvInt64("MAX_EXPOSED_PORTS", 128)
)
```


The load generator consumes from a queue task to play the videos with a Go chrome driver. It also can be set to expose
a subset of the generated tasks over the chrome remote debug protocol: just set the MaxExposedPorts to a value greater than 0.(You can also keep the default value)

- Replace the url of `ServiceURL` using the domain name of the Cloud entrypoint or Edge entrypoint (depending on whether you want the load generator to download the videos directly from the Cloud or passing through the edge). These urls (cloudURL or edgeURL) can be found in the configuration file `deployment/variants/values.cloud.yaml`
- The ClientUrl variable is set as the url on which the video client is available. If the metrics collector and the load generator are deployed locally ==>  http://localhost:8880/samples/dash-if-reference-player-api-metrics-push/index.html
- The PostMetricsEndPoint is set to the url of the metrics server. If the metrics collector and the load generator are deployed locally ==> http://localhost:8080/v1/video-reproduction
- The other values tune the simulation.

### Building and running the Load Generator

Two dockerfile are available:

- `loadgen-chrome.Dockerfile` for development purpose - you can ignore it; you will need to mount the code as a volume if you use this container Dockerfile;
- `loadgen-chrome.prod.Dockerfile` is a multi-stage Docker image with the minimum requirements to run the load generator using low resources.

Example of commands to build the dev load generator:

```bash
    cd load-generator/
    docker build -t aleskandro/mora-load-generator:debug-latest . -f loadgen-chrome.Dockerfile  # Build the container
    docker run -p 9222-9350 -it -v $(pwd):/go/src/load-generator aleskandro/mora-load-generator:debug-latest bash 
```



# TODOs

- **VideoProcessing**: Online-Offline encoding
- ...

