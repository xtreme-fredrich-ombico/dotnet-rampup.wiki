We will install PCF Dev locally to simulate the PCF environment. Prior to this, you must have [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and the [CF CLI](https://github.com/cloudfoundry/cli) installed. You will need to setup a free account on the Pivotal Network as you download PCF Dev from [here](https://network.pivotal.io/products/pcfdev). Follow the instructions [here](https://docs.pivotal.io/pcf-dev/install-osx.html) to install it on OSX.

Once downloaded, follow the instructions below (your version might be different):
```
cd ~/Downloads
./pcfdev-v0.28.0+PCF1.11.0-osx
cf dev start
```
This will prompt you for your Pivotal Network email and password. This takes like 10-15 min or more to install.

Once complete, run:
```
   cf login -a https://api.local.pcfdev.io --skip-ssl-validation
```
with the provided admin user and password (`admin`/`admin`). When prompted for an `org`, choose `1. pcfdev-org`:
```
API endpoint: https://api.local.pcfdev.io

Email> admin

Password> 
Authenticating...
OK

Select an org (or press enter to skip):
1. pcfdev-org
2. system

Org> 1
Targeted org pcfdev-org

Targeted space pcfdev-space


                
API endpoint:   https://api.local.pcfdev.io (API version: 2.82.0)
User:           admin
Org:            pcfdev-org
Space:          pcfdev-space

```

Take note of the user, password, api, org, and space as these will be used in a future tutorial.

The web interface is available at https://apps.local.pcfdev.io/.

### PCF Dev stopped working?
If typing `cf apps` gives you something like:
```
Getting apps in org pcfdev-org / space pcfdev-space as admin...
FAILED
Error performing request: Get https://api.local.pcfdev.io/v2/spaces/8e50d59b-5e3d-42f2-a842-60805a0f78c1/summary: dial tcp 192.168.11.11:443: connect: host is down
TIP: If you are behind a firewall and require an HTTP proxy, verify the https_proxy environment variable is correctly set. Else, check your network connection.
```

Then it could be that VirtualBox may have shutdown or rebooted. This could happen when your computer goes to sleep. Run the following command to start it up again:
```
cf dev start
```

Your app should be back up without having to re-deploy.

**Up next:** [[Building your first app]]

**References**  
[PCF Dev Download](https://network.pivotal.io/products/pcfdev)  
[Installing PCF Dev on Mac OS X](https://docs.pivotal.io/pcf-dev/install-osx.html)  