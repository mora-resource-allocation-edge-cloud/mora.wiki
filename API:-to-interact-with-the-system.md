For simplicity, in this page we will consider that cloudURL has the default value: `https://cloud-vms-1.particles.dieei.unict.it`. Replace it with the domain name of your edge or cloud node.



## Add a video in the repository
Use a software like GetIt, or Postman (Instructions are adapted to GetIt )


1. First, we will add a user "test":

        launch a POST request for http://cloud-vms-1.master.particles.dieei.unict.it/vms/register

        In the body, select RAW, JSON and add the content: {"username":"test", "password":"test123"}.


2. Now, let's add a video. First we add the meta information (name and author). To this aim, follow the instructions above.

        launch a POST request for http://test:test123@cloud-vms-1.master.particles.dieei.unict.it/vms/videos 

   where test is the username and test123 is the password corresponding.

        In the body, select RAW, Json and add the content:  {"name": "my video", "author": "test"}

You will receive an answer of the following type
```
  {
  "name" : "my 3rd video",
  "author" : "test",
  "_id" : "60f18bb5d6fb841642769bd4",
  "status" : "WaitingUpload",
  "user" : "60e5706e3c0a59344cca1e78"
   }
```

From the answer, note the value of `_id`, which is the identifier of the content and that we will call `$content_id` in what follows. This value is needed in order upload the video file (`$content_id`).

3. finally, we can upload the video file. To this aim, follow the instructions above.

        launch a POST request for http://test:test123@cloud-vms-1.master.particles.dieei.unict.it/vms/videos/$content_id

where $content_id is defined in the previous point.

        In the body select Form Data, Add Key Value Pair and add the following: Key=file and instead of text clique on data and choose your video

To check the video processing while is going on, run in VM:
```
   kubectl logs  podname 
```
When the processing finishes, you'll see `processed`.

To check if the video has been correctly created in the server, from the VM, do:
```
   kubectl exec -it videoserver-videoprocessing-55459945f6-vqm2x sh
   cd /videofiles
   ls   
```
(change the name of the `videoserver-videoprocessing-...` with yours.

You should see, for each video, `<id_of_the_video>` and `<id_of_the_video>.tar`. Check if several chunks and the mpd files have been created for the video
```
   cd <id_of_the_video>
   ls
```
## Retrieve a video

To get the list of videos available in the server, send a GET request  in Postman
to `http://test:test123@cloud.cluster/vms/videos/`

where you might need to change `cloud.cluster` with the name of your cluster and `test123` with your username.

In order to download a video

    launch a Get request for http://test:test123@cloud-vms-1.master.particles.dieei.unict.it/vms/videos/$content_id


## Check the stored videos
Launch a Get request for `http://cloud-vms-1.master.particles.dieei.unict.it/vms/videos` ti get the list of stored videos. If you do this on the cloud node, that list corresponds to the entire available catalog. Instead, if you do this in the edge node, that list corresponds to the cached content
