We will install PCF Dev locally to simulate the PCF environment. Prior to this, you must have [VirtualBox](https://www.virtualbox.org/wiki/Downloads) installed. You will need to setup a free account on the Pivotal Network as you download PCF Dev from [here](https://network.pivotal.io/products/pcfdev). Follow the instructions [here](https://docs.pivotal.io/pcf-dev/install-osx.html) to install it on OSX.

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

**Up next:** [[Building your first app]]

**References**  
[PCF Dev Download](https://network.pivotal.io/products/pcfdev)  
[Installing PCF Dev on Mac OS X](https://docs.pivotal.io/pcf-dev/install-osx.html)  