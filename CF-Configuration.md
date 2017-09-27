One of the tools **Steeltoe** provides is something we already used, the **Steeltoe.Extensions.Configuration.CloudFoundry** package, which we used in [[Connect to a DB on CF]]. This package makes the Cloud Foundry environment variables `VCAP_APPLICATION`, `VCAP_SERVICES` and `CF_*` accessible to our .NET app.

- `VCAP_SERVICES` - provides external services (DB, Caches, etc)
- `VCAP_APPLICATION` - provides info about our instances (url, memory and disk limits, etc)
- `CF_*` - e.g. `CF_INSTANCE_GUID`, `CF_INSTANCE_ADDR`, and `CF_INSTANCE_INDEX` provide instance-specific details


**References**  
[Cloud Foundry Environment Variables](https://docs.run.pivotal.io/devguide/deploy-apps/environment-variable.html)