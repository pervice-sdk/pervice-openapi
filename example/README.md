## Example

For an OpenAPI document defining `GET /users/{id}` with operation ID `getUser`, create `pervice_openapi.yaml`:

```yaml
specs:
  - url: https://example.com/openapi.json
    output: lib/api
```

Generate the client:

```sh
dart run pervice_openapi
```

Configure Dio and call the generated service:

```dart
import 'package:dio/dio.dart';
import 'api/api.dart';

Future<void> main() async {
  Api.setup(Dio(BaseOptions(baseUrl: 'https://example.com')));

  final user = await GetUser(id: '123').request();
  print(user.name);
}
```

Replace the example URLs with your OpenAPI document and API server URLs.
