---
title: Application Exports
order: 7
---

Many apps offer a service for people or other systems, such as a web interface. An app declares such a service as an _export_ in its [manifest](../internals#app-manifest), so that management tools can find the service, show it in the context of the app, and make it reachable. Rugix Ctrl does not make exports reachable by itself. It reports them, and a management tool, such as a [fleet management](../../integration/fleet-management/) agent, decides whether and to whom it makes them reachable.

## Declaring Exports

`rugix-bundler apps pack` declares an export with `--export`, which lists the fields of the export as comma-separated `NAME=VALUE` pairs. For example, a Docker Compose app whose dashboard listens on port 8080 of the device:

```yaml title="docker-compose.yml"
services:
  dashboard:
    image: example/dashboard:1
    ports:
      - "127.0.0.1:8080:80"
```

```shell
rugix-bundler apps pack docker-compose \
    --app my-app \
    --export 'id=dashboard,protocol=http,port=8080,title=Dashboard' \
    --export 'id=api-docs,protocol=http,port=8080,path=/docs/,title=API Reference' \
    docker-compose.yml \
    my-app.rugixb
```

Rugix Bundler writes the exports into `app.toml`:

```toml title="app.toml"
[[exports]]
protocol = "http"
id = "dashboard"
title = "Dashboard"
port = 8080

[[exports]]
protocol = "http"
id = "api-docs"
title = "API Reference"
port = 8080
path = "/docs/"
```

The option may be repeated, and the order of the exports matters: the first export is the app's primary interface, which tools may open by default. Values cannot contain commas. Rugix Bundler refuses to pack an app with an invalid export.

## Export Fields

| Field      | Required | Description                                                                                                                                                                                        |
| ---------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`       | Yes      | Stable identifier, unique within the app: lowercase letters, digits, and hyphens, starting with a letter, at most 63 characters. Tools refer to the export by it, so keep it between app versions. |
| `protocol` | Yes      | Protocol of the service. `http` is plain HTTP/1.1, including WebSocket upgrades.                                                                                                                   |
| `title`    | No       | Name shown to users, 1 to 64 characters. Defaults to `id`.                                                                                                                                         |
| `port`     | Yes      | Port, 1 to 65535, on which the workload accepts connections on `127.0.0.1`.                                                                                                                        |
| `path`     | No       | Path that clients open: at most 1024 characters, starting with a single `/`, without a query, fragment, or whitespace. Defaults to `/`.                                                            |

Several exports may share a port, for example, with different paths. The path does not restrict access: a tool that makes an export reachable makes its whole port reachable. Clients reach an export through a tool that encrypts the connection, such as a proxy, so the workload speaks plain HTTP.

## Inspecting Exports

`rugix-ctrl apps info APP` reports the exports of the active generation, with the defaults of `title` and `path` applied:

```json
{
  "exports": [
    {
      "protocol": "http",
      "id": "dashboard",
      "title": "Dashboard",
      "port": 8080,
      "path": "/"
    },
    {
      "protocol": "http",
      "id": "api-docs",
      "title": "API Reference",
      "port": 8080,
      "path": "/docs/"
    }
  ]
}
```

Without an active generation, the output has no `exports`. The [JSON Schema of the output](https://github.com/rugix/rugix/blob/main/schemas/rugix-ctrl-output-app-info.schema.json) describes the fields.

## Security

An export carries no authentication. A tool that makes an export reachable decides who may reach the device, and the workload authenticates users itself if it needs to. Bind the service to `127.0.0.1`, as in the example above, so that it is reachable only through such a tool and not from the device's networks.

## Compatibility

Rugix Ctrl and Rugix Bundler support exports since version 1.6.0. Rugix Ctrl 1.5.1 and earlier ignore them.

Later versions of Rugix add protocols and optional fields to exports without changing the [format version](../internals#format-versions) of the manifest. So that no Rugix Ctrl version acts on a partial understanding of an export, Rugix Ctrl skips an export with a protocol or a field that it does not know, or with an invalid value, and reports the other exports. Skipped exports never prevent the installation or activation of an app. Rugix Ctrl logs a warning for each of them when it installs the generation.

Fields whose names start with `x-` are reserved for management tools. Rugix Ctrl does not interpret them, never skips an export because of them, and reports them unchanged as `extensions` of the export. `--export` does not support them.
