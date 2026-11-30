## Introduction

Generate Dart models, enums, and [Pervice](https://github.com/pervice-sdk/pervice) services from OpenAPI JSON documents. No build_runner required, with few dependencies and fast generation of clean, well-organized code with helpful comments.

## Why Pervice OpenAPI?

| Feature | Description |
| ------- | ----------- |
| 🍃 **Lightweight** | Few dependencies and no build_runner required. |
| ⚡ **Fast generation** | Generate models and services directly from OpenAPI documents. |
| ✍️ **Readable output** | Concise, well-organized code with clear comments that feels handwritten. |

## Quick Start

### Configure

Create `pervice_openapi.yaml` in your project root.

```yaml
specs:
  - url: https://example.com/openapi.json
    output: lib/api
```

### Generate

```sh
dart run pervice_openapi
```

This creates `enum/`, `model/`, and `service/` directories under `lib/api`, plus an `api.dart` file exporting the generated types. The setup class follows the output directory name: `lib/api` generates `Api`, and `lib/admin_api` generates `AdminApi`.

### Use the generated API

Configure the client before using generated services.

```dart
import 'package:dio/dio.dart';
import 'api/api.dart';

void main() {
  Api.setup(Dio(BaseOptions(baseUrl: 'https://example.com')));
}
```

## Configuration

Optional settings apply to every entry in `specs`.

```yaml
service:
  # Output subdirectory relative to each spec's output directory.
  path: service

  # Naming strategy: 'operationId' uses the operation ID when available,
  # falling back to the HTTP method and path. 'path' always uses the latter.
  naming: operationId

  # Prefix and suffix added to generated class names, not filenames.
  prefix: ''
  suffix: ''

  # Delete existing contents of this subdirectory before generation.
  # Set to false to preserve existing files.
  clean: true

# Models and enums support the same options, except naming.
model: ...
enum: ...

# Custom header prepended to every generated Dart file.
# Include comment markers because this text is inserted as written.
header: |
  // Copyright 2026 Example.
```
