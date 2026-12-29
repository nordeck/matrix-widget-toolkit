FROM ghcr.io/nordeck/matrix-widget-toolkit/widget-server:1@sha256:0af9f1d6b76d5c09075863f5606febceaec3c2ae775218073d46e686f74d7cb6

# Allow loading images from all HTTP(s) URLs and blobs
ENV CSP_IMG_SRC="http: https: blob:"
# Also with fetch/XMLHttpRequest
ENV CSP_CONNECT_SRC="http: https: blob:"

ADD build /usr/share/nginx/html/
