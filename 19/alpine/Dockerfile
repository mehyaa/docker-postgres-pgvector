FROM postgres:19-alpine AS builder

RUN apk add --update --no-cache \
    build-base \
    clang22 \
    llvm22

COPY --from=pgvector-src / /usr/src/pgvector

WORKDIR /usr/src/pgvector

RUN make

RUN make install DESTDIR=/tmp/rootfs

FROM postgres:19-alpine

COPY --from=builder /tmp/rootfs/ /
