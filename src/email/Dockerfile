# Copyright The OpenTelemetry Authors
# SPDX-License-Identifier: Apache-2.0


FROM docker.io/library/ruby:4.0.10-alpine3.25@sha256:2683bb75460193a2a7c3bb63189929587a224bcdeeb01247361350a588969208 AS builder

COPY ./src/email/Gemfile Gemfile
COPY ./src/email/Gemfile.lock Gemfile.lock

RUN apk update && \
    apk add make gcc musl-dev gcompat && \
    bundle install

FROM docker.io/library/ruby:4.0.10-alpine3.25@sha256:2683bb75460193a2a7c3bb63189929587a224bcdeeb01247361350a588969208

# The base image bundles the debug gem; the email service does not use it (not in the Gemfile).
# Remove it so its CVEs (CVE-2026-162279, CVE-2026-162280, fixed in debug 1.11.2) do not ship.
RUN gem uninstall -i "$(ruby -e 'print Gem.default_dir')" --all --ignore-dependencies --executables debug

COPY --from=builder /usr/local/bundle/ /usr/local/bundle/

WORKDIR /email_server

COPY ./src/email/views/ views/

COPY ./src/email/Gemfile Gemfile
COPY ./src/email/Gemfile.lock Gemfile.lock
COPY ./src/email/email_server.rb email_server.rb

ARG EMAIL_PORT=6060
EXPOSE ${EMAIL_PORT}
RUN addgroup -S -g 65532 nonroot && adduser -S -D -u 65532 -G nonroot -h /home/nonroot nonroot
USER 65532:65532
ENTRYPOINT ["bundle", "exec", "ruby", "email_server.rb"]
