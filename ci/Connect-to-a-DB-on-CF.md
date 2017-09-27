**Git initial tag:** [ci-deploy-cf-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/ci-deploy-cf-start)

In this section, we'll configure our app to talk to a db on our cf instance.

First, let's take a look at the services available. Type:
```
cf marketplace
```
and you should see something like:
```
Getting services from marketplace in org pcfdev-org / space pcfdev-space as admin...
OK

service        plans             description
local-volume   free-local-disk   Local service docs: https://github.com/cloudfoundry-incubator/local-volume-release/
p-mysql        512mb, 1gb        MySQL databases on demand
p-rabbitmq     standard          RabbitMQ is a robust and scalable high-performance multi-protocol messaging broker.
p-redis        shared-vm         Redis service to provide a key-value store

TIP:  Use 'cf marketplace -s SERVICE' to view descriptions of individual plans of a given service.
```

We'll be utilizing the `p-mysql` service under the `512mb` plan with our app. Let's create it:
```
cf create-service p-mysql 512mb notes-db
```
should return something like:
```
Creating service instance notes-db in org pcfdev-org / space pcfdev-space as admin...
OK
```

Now let's manually bind this service to our app:
```
cf bind-service notes notes-db
```

This connects the service to our app, but we still need to get the mysql db name, host, user, and password. This can be displayed by typing:
```
cf env notes
```
which returns something like:
```
Getting env variables for app notes in org pcfdev-org / space pcfdev-space as admin...
OK

System-Provided:
{
 "VCAP_SERVICES": {
  "p-mysql": [
   {
    "credentials": {
     "hostname": "mysql-broker.local.pcfdev.io",
     "jdbcUrl": "jdbc:mysql://mysql-broker.local.pcfdev.io:3306/cf_f74402be_0b71_4383_8439_f30927393947?user=y9vAXZ49XNO84byl\u0026password=5Q981AMslGj3rsym",
     "name": "cf_f74402be_0b71_4383_8439_f30927393947",
     "password": "5Q981AMslGj3rsym",
     "port": 3306,
     "uri": "mysql://y9vAXZ49XNO84byl:5Q981AMslGj3rsym@mysql-broker.local.pcfdev.io:3306/cf_f74402be_0b71_4383_8439_f30927393947?reconnect=true",
     "username": "y9vAXZ49XNO84byl"
    },
    "label": "p-mysql",
    "name": "notes-db",
    "plan": "512mb",
    "provider": null,
    "syslog_drain_url": null,
    "tags": [
     "mysql"
    ],
    "volume_mounts": []
   }
  ]
 }
}
...
```

The section of interest to us is in the `VCAP_SERVICES` object. Let's update our the code accordingly. In `appsettings.json`, replace `DB_HOST`, `DB_NAME`, `DB_USER`, and `DB_PASS` with:

```
"vcap:services:p-mysql:0:credentials:hostname": "localhost",
"vcap:services:p-mysql:0:credentials:name": "notes",
"vcap:services:p-mysql:0:credentials:username": "root",
"vcap:services:p-mysql:0:credentials:password": "password"
```

Note the structure of the variables and how they map to the json structure of `VCAP_SERVICES`.

Update `Startup.cs` with the new variables:
```c#
var hostname = $@"{Configuration["vcap:services:p-mysql:0:credentials:hostname"]}";
var name     = $@"{Configuration["vcap:services:p-mysql:0:credentials:name"]}";
var username = $@"{Configuration["vcap:services:p-mysql:0:credentials:username"]}";
var password = $@"{Configuration["vcap:services:p-mysql:0:credentials:password"]}";
```

However, we also need to add a new NuGet package to read from `VCAP_SERVICES` easier. Add the **Steeltoe.Extensions.Configuration.CloudFoundry** package. Then update the `ConfigurationBuilder` setup to add cloud foundry:
```c#
Configuration = new ConfigurationBuilder()
    .SetBasePath(env.ContentRootPath)
    .AddJsonFile("appsettings.json")
    .AddEnvironmentVariables()
    .AddCloudFoundry() // <-- new!
    .Build();
```

The last thing we need to do is to update our `manifest.yml`. We need to specify `notes-db` as a service to bind to:
```yml
---
applications:
- name: notes
  host: notes
  buildpack: https://github.com/cloudfoundry/dotnet-core-buildpack.git
  services:  # <-- new!
  - notes-db
```

That's it! Push up the code, wait for it to deploy, and then run a GET on http://notes.local.pcfdev.io/api/notes. You should see:
```json
[
    {
        "id": 1,
        "body": "Note 1"
    }
]
```


**Git tag:** [ci-smoke-test-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/ci-smoke-test-start)

**Up next:** [[Smoke tests]]