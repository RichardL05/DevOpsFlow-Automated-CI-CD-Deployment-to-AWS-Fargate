# Application settings

`application.properties` holds the service's configuration:

| Setting | Meaning |
| --- | --- |
| `spring.application.name` | The service name, `devopsflow` |
| `server.port` | Port to listen on: the `PORT` environment variable, or 8080 |
| `server.address` | Network address to listen on: `SERVER_ADDRESS`, or `127.0.0.1` (this computer only). The container sets it to `0.0.0.0` so AWS can reach it. |
| `management.endpoints.web.exposure.include` | Only the `health` status endpoint is exposed |
| `management.endpoint.health.show-details` | Health shows only UP or DOWN, with no internal details |
| `server.error.*` | Error responses never include stack traces or internal messages |
