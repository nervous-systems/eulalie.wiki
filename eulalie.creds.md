This namespace contains utility functions for retrieving credentials via the
environment, and via instance metadata (when running on EC2).  Eulalie functions
which communicate with remote services generally accept a `creds` argument,
having keys `:access-key`, `:secret-key`, and, optionally `:token`, `:region` & `:endpoint`.

 - As per the [AWS SDK](http://aws.amazon.com/sdk-for-java/), in the absence of
`:region`, the default region for the given service will be used.  In general,
this is `:us-east-1`.
 - If `:endpoint` is absent, it'll revert to the default endpoint for the service
and region.

# env

```clojure
(env)
```

 - Constructs a credentials map by reading the `AWS_SESSION_TOKEN`,
`AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` environment variables
 - Useful when running on Lambda


# iam

```clojure
(iam)
(iam role-name)
```

 - Returns a credentials map which will be resolved, at request time, into the current instance credentials for the given IAM role (or the default role, if no argument is provided)
 - Credentials will be cached until expiry
 - To immediately resolve the credentials prior to your application's initial service request, use `eulalie.creds/refresh!`