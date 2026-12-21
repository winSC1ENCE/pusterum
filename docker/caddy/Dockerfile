# Caddy with the rate-limit module (github.com/mholt/caddy-ratelimit), pinned by digest/commit.
FROM caddy:2.11-builder-alpine@sha256:9b3b78b3c3217d80a9c3b1ed0bef225f88a08b13b6ab49d2acb9c25236ce2d8b AS builder
# Module downloads (proxy.golang.org) fail now and then – retry instead of failing CI or a deploy
RUN for attempt in 1 2 3; do \
        xcaddy build --with github.com/mholt/caddy-ratelimit@5625512f24f6f59d6f64fb3aafe5eecff0b286db \
            && exit 0; \
        echo "xcaddy build failed (attempt $attempt of 3)" >&2; \
        if [ "$attempt" -lt 3 ]; then sleep 20; fi; \
    done; exit 1

FROM caddy:2.11-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
