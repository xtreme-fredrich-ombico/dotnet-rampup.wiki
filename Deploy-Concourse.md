In this section, you'll install Concourse, a Continuous Integration tool, into your local machine.

First, install [VirtualBox](https://www.virtualbox.org/wiki/Downloads), to manage the VM.

Next install the [bosh cli](https://bosh.io/docs/cli-v2.html#install), which will manage Concourse and abstract out the VM. For Macs, select the link  with the `-darwin-amd64` suffix. Follow the instructions to make the bosh cli executable and accessible from anywhere.
```
chmod +x ~/Downloads/bosh-cli-*
sudo mv ~/Downloads/bosh-cli-* /usr/local/bin/bosh
```

Then, download the Concourse Lite deployment manifest, `concourse-lite.yml`, from the latest [Concourse release](https://github.com/concourse/concourse/releases/latest). In the directory where you downloaded the file, run:
```
bosh create-env concourse-lite.yml
```

The Concourse web server will be running at http://192.168.100.4:8080.

