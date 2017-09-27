**Git initial tag:** [ci-blue-green-deployment-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/ci-blue-green-deployment-start)

When backend apps need to be upgraded, it would be disadvantageous for the server to be unavailable during this time. Users would be unable to access the app, which leads to less traffic and frustration for the website and the company. However there are ways around this, with the idea of zero downtime deployment. One such method is [Blue-Green Deployment](https://docs.pivotal.io/pivotalcf/1-12/devguide/deploy-apps/blue-green.html).

In this section, we'll demonstrate a simple zero downtime deployment solution on our Concourse pipeline using the [cf-resource](https://github.com/concourse/cf-resource).

First, we'll show what happens without the solution. We'll ping our server every 5 seconds and do a `cf push` in the mean time. 

Install the [watch](https://en.wikipedia.org/wiki/Watch_(Unix)) program:
```
brew install watch
```

Now run the following:
```
watch -n 5 "curl -s http://notes.local.pcfdev.io/api/notes"
```

This will print out something like:
```
Every 5.0s: curl -s http://notes.local.pcfdev.io/api/notes

[{"id":1,"body":"Note 1"},{"id":2,"body":"Write code"}]
```

Now in a separate terminal window, run:
```
fly -t ci trigger-job --job=pipeline/test
```

This will trigger the **tests** job which will deploy the app again. While this is occurring, monitor the output of `watch`. You'll see a 404 indicating the app is not accessible during this time:
```
Every 5.0s: curl -s http://notes.local.pcfdev.io/api/notes

404 Not Found: Requested route ('notes.local.pcfdev.io') does not exist.
```

The **cf resource** has an optional `current_app_name` parameter which, if set, will do a zero-downtime deployment. In `pipeline.yml` on the bottom of the `test` job, as part of the `params` sectioon, add:
```
      current_app_name: notes
```

Once the previous job is done, update the pipeline using `fly` and trigger the job again:
```
fly -t ci set-pipeline -p pipeline -c ci/pipeline.yml -l ci/variables.yml
fly -t ci trigger-job --job=pipeline/test
```

As you monitor the output of `watch` this time, the app will continue to return the an HTTP 200 with the array of notes.

**Git tag:** [steeltoe-config-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/steeltoe-config-start)

**Up next:** [[Steeltoe Intro]]