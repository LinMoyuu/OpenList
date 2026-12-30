FROM --platform=$BUILDPLATFORM alpine:3.23 AS assets
RUN apk add --no-cache ca-certificates tzdata && mkdir -p /state/data

FROM alpine:3.23
ARG TARGETARCH
WORKDIR /opt/openlist
COPY --from=assets /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/ca-certificates.crt
COPY --from=assets /usr/share/zoneinfo/ /usr/share/zoneinfo/
COPY --from=assets --chown=1001:1001 /state/ ./
COPY --chmod=755 openlist-${TARGETARCH} ./openlist
COPY LICENSE ./
ENV TZ=Asia/Shanghai HOME=/opt/openlist/data
USER 1001:1001
VOLUME ["/opt/openlist/data"]
EXPOSE 5244
CMD ["./openlist", "server", "--no-prefix"]
