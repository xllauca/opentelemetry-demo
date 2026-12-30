# Image Provider

Serves the demo's static images (product photos, logos and banners) from
nginx with the OpenTelemetry module enabled, so every image request produces
a trace.

The nginx configuration is rendered at startup from `nginx.conf.template`
with `envsubst`, using `OTEL_COLLECTOR_HOST`, `OTEL_COLLECTOR_PORT_GRPC`,
`OTEL_SERVICE_NAME`, `OTEL_SERVICE_NAMESPACE` and `IMAGE_PROVIDER_PORT`. It is
written to `/tmp/nginx.conf`, so the container can run with a read-only root
filesystem.

Images live in `static/` and are copied into the image at build time.
