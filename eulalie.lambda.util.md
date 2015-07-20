Convenience functions for performing common
[Lambda](http://aws.amazon.com/documentation/lambda/) operations.  If consuming
the library from Clojure/JVM, there are double-bang `!!`/synchronous versions of
all of these functions available.

# invoke!

```clojure
(invoke! creds fn-name type payload & [{:keys [client-context log-type}]])
```

- Returns a channel containing a single variant `[:ok edn]` or `[:error {:keys [type message]}]`
 - This technique is specifically for communicating application-level error conditions - in the event of service-level errors (invalid function name, etc.), the channel will contain an `ex-info` object - i.e. an Exception/Error, with an associated map having `:type` & `:message` keys.
- `type` is one of `:event`, `:request-response` or `:dry-run`
- `payload` & `client-context` are arbitrary EDN, which'll be transformed into JSON
- `log-type` one of `:none`, `:tail`
 - If `:tail`, the variant will have a metadata key `:log-result`

## Example

```clojure
(invoke! creds :dog-bark :request-response {:name "Everyone"})
;; => [:ok "I'm barking at: Everyone"]

(invoke! creds :dog-bark :dry-run {:name "Everyone"})
;; => [:ok ""]

(invoke! creds :dog-bark :request-response {:name "Postman"})
;; => [:error {:type :handled
               :message "I'm sorry, I don't really want to bark at you"}]
```