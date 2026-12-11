# anyoauth_client

Google and GitHub login for your app. [Quickstart](https://anyoauth.com/docs/) · [Frontend integrations](https://anyoauth.com/docs/frontend-integrations/) · [Custom integration](https://anyoauth.com/docs/custom-integration/)

## Install

Dart 3.3+: add `anyoauth_client: { path: /absolute/path/to/anyoauth-flutter }` to pubspec dependencies and run `dart pub get`.

The new helpers are in the updated source; initial published `0.1.0` packages predate them. Registry publication and GitHub source distribution are separate steps.

## Use your backend

Open your backend's login route to sign in. Its confidential SDK verifies the result and establishes the application session. Client secrets stay on the backend. Browser-only OAuth is deferred. Native callbacks must use HTTPS or HTTP loopback; app-resume behavior is application-owned.

For existing code integrations, local helpers remain available:

```dart
import 'dart:io';
import 'package:anyoauth_client/anyoauth_client.dart';

String env(String key, String fallback) => Platform.environment[key] ?? fallback;
void main() {
final client = AnyOAuth(clientId: env("ANYOAUTH_CLIENT_ID", "YOUR_CLIENT_ID"), baseUrl: env("ANYOAUTH_API_ORIGIN", "https://api.anyoauth.com"));

final transaction = client.createLoginAttempt();
// Persist the transaction in the initiating session.
final authorizationUrl = client.createLoginURL(provider: "google", redirectUri: env("ANYOAUTH_REDIRECT_URI", "https://your-app.example/auth/callback"), state: transaction.state, codeChallenge: transaction.codeChallenge);
}
```

Persist the generated attempt before navigation and validate the callback against its saved state and expiry. Your backend redeems the code with the original verifier and client secret. [Callback protection](https://anyoauth.com/docs/redirects/).

## Reference and compatibility

[sdk.json](sdk.json) defines public methods, inputs, outputs and supported managed integrations. [schema.json](schema.json) contains HTTP and SDK models. Field names stay camelCase; methods use the language's normal casing. Existing SDK methods and HTTP payloads remain compatible.

- `createLoginAttempt`
- `createLoginURL`
- `validateLoginCallback`

## Verify

Run `node verify.mjs` with the native toolchain installed. Tests use local fixtures, not production credentials.

License: MIT.

## Source and releases

Repository: https://github.com/AnyOAuth/anyoauth-flutter

Initial source prerelease: https://github.com/AnyOAuth/anyoauth-flutter/releases/tag/v0.2.0. See the installation section for availability of the new API. Source is generated in the AnyOAuth monorepo; propose changes there so every language stays aligned. Registry publication and GitHub distribution are separate release steps.
