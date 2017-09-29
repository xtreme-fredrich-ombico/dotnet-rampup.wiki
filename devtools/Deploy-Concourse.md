In this section, you'll install Concourse, a Continuous Integration tool, into your local machine. We'll use this to build, test, and deploy the .NET app to CF.

First, install [VirtualBox](https://www.virtualbox.org/wiki/Downloads), to manage the VM.

Next install the [bosh cli](https://bosh.io/docs/cli-v2.html#install), which will manage Concourse and abstract out the VM. For Macs, select the link  with the `-darwin-amd64` suffix. Follow the instructions to make the bosh cli executable and accessible from anywhere.
```
chmod +x ~/Downloads/bosh-cli-*
sudo mv ~/Downloads/bosh-cli-* /usr/local/bin/bosh
```

Then download the Concourse Lite deployment manifest, `concourse-lite.yml`, from the latest [Concourse release](https://github.com/concourse/concourse/releases/latest). Run:
```
mv ~/Downloads/concourse-lite.yml ~
bosh create-env ~/concourse-lite.yml
```
It will take a few minutes to deploy Concourse. Once deployed, the server will be running at http://192.168.100.4:8080.

Finally download the [fly cli](https://concourse.ci/downloads.html), a tool for interacting with Concourse. Select the OS X version under **Fly Binaries**. Once downloaded, run:
```
chmod +x ~/Downloads/fly_* 
sudo mv ~/Downloads/fly_* /usr/local/bin/fly
fly -t ci login -c http://192.168.100.4:8080
```
This makes `fly` executable, accessible anywhere, and configures it to target our local concourse instance.

### Concourse stopped working?
If Concourse was previously available at http://192.168.100.4:8080 but now is unavailable, then the VirtualBox VM may have shutdown or rebooted. This could happen when your computer goes to sleep. Open the `concourse-lite-state.json` file which should be in the `~/` folder, next to `concourse-lite.json`. Remove the `current_manifest_sha` line. Then recreate the environment:
```
bosh create-env ~/concourse-lite.yml
```


**Up next:** [[PCF Dev]]

**References**  
[Bosh docs](http://bosh.io/)  
[Bosh tips](https://bosh.io/docs/bosh-lite#tips)  
[Concourse docs](https://concourse.ci/)  
