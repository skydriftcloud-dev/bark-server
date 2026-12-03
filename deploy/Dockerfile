
FROM golang:1-alpine AS builder

COPY . /go/src/github.com/finb/bark-server

WORKDIR /go/src/github.com/finb/bark-server

ARG BUILD_VERSION=dev
ARG BUILD_DATE=unknown
ARG COMMIT_SHA1=unknown

RUN set -ex \
    && apk add --no-cache gcc libc-dev \
    && go install -trimpath -ldflags \
        "-X 'main.version=${BUILD_VERSION}' \
         -X 'main.buildDate=${BUILD_DATE}' \
         -X 'main.commitID=${COMMIT_SHA1}' \
         -w -s"

FROM alpine

LABEL maintainer="mritd <mritd@linux.com>"

RUN echo 'hosts: files dns' > /etc/nsswitch.conf

ARG TIMEZONE=Asia/Shanghai

ENV TZ=${TIMEZONE}

RUN set -ex \
    && apk upgrade \
    && apk add --no-cache bash ca-certificates tzdata \
    && ln -sf /usr/share/zoneinfo/${TZ} /etc/localtime \
    && echo ${TZ} > /etc/timezone

COPY --from=builder /go/bin/bark-server /usr/local/bin/bark-server
COPY --from=builder /go/src/github.com/finb/bark-server/deploy/entrypoint.sh /entrypoint.sh

VOLUME /data

EXPOSE 8080

ENTRYPOINT ["/entrypoint.sh"]

CMD ["bark-server"]
