MayRest is a wrapper around the standard dart `http` library, that generally simplifies calls.

It has some useful features like being able to set default headers, and a token, so that you don't have to specify them in every call.

All requests will try to use the token from [`Session.token`](https://github.com/Kibibibit/geoff/wiki/Session#static-string-token) unless overwritten.

***

## API
### Static Getters
#### `static Map<String, String> get defaultHeader`
These are the default headers added to every api call made. If you pass anything into the `headers` field of a call, these will be overridden. Defaults to:
```dart
static Map<String, String> defaultHeaders = {
    'Content-Type': 'application/json',
    'Accept': 'application/json'
  };
```

### Static Methods
#### `static void disableColors`
Disables the colors for the static `MayRest` `Log` object.

#### `static void setDefaultHeaders(Map<String, String> headers)`
Overrides the default headers added to each call.

#### `static Future<Response> get(String url, {bool quiet, String? token, bool noToken, Map<String,String>? headers})`
Makes a get request to `url`. If `quiet`, no logs will show. If `noToken`, regardless of tokens set, no auth token will be passed. `headers` passed will be added to `defaultHeaders`. If any headers overlap, they will be overwritten. `token` allows you to use a different token in each request, rather than the token stored in [`Session.token`](https://github.com/Kibibibit/geoff/wiki/Session#static-string-token)

#### `Future<Response> post(String url, {Object? body, bool quiet, String? token, bool noToken, Map<String,String>? headers})`
Posts `body` to `url`. All other parameters behave the same as [`get`](https://github.com/Kibibibit/geoff/wiki/MayRest#static-futureresponse-getstring-url-bool-quiet-string-token-bool-notoken-mapstringstring-headers)

#### `static Future<Response> put(String url, {Object? body, bool quiet, String? token, bool noToken, Map<String,String>? headers})`
Puts `body` at `url`. All other parameters behave the same as [`get`](https://github.com/Kibibibit/geoff/wiki/MayRest#static-futureresponse-getstring-url-bool-quiet-string-token-bool-notoken-mapstringstring-headers)

#### `static Future<Response> delete(String url, {Object? body, bool quiet, String? token, bool noToken, Map<String,String>? headers})`
Deletes `body` at `url`. All other parameters behave the same as [`get`](https://github.com/Kibibibit/geoff/wiki/MayRest#static-futureresponse-getstring-url-bool-quiet-string-token-bool-notoken-mapstringstring-headers)

#### `static Future<Respones> patch(String url, {Object? body, bool quiet, String? token, bool noToken, Map<String,String>? headers})`
Makes a patch request to `url`, with body `body`. All other parameters behave the same as [`get`](https://github.com/Kibibibit/geoff/wiki/MayRest#static-futureresponse-getstring-url-bool-quiet-string-token-bool-notoken-mapstringstring-headers)

