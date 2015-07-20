Utility functions for retrieving credentials.

# [env]

```clojure
(env)
```

 - Constructs a credentials map by reading the `AWS_SESSION_TOKEN`,
`AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` environment variables
- Useful when running on Lambda