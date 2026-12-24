FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

# References:
#   https://www.sqlite.org/howtocompile.html
#   https://www.sqlite.org/compile.html

ARG SQLITE_VERSION=3550000

WORKDIR /tmp

ADD https://www.sqlite.org/2026/sqlite-amalgamation-${SQLITE_VERSION}.zip .

RUN apk add --no-cache \
    build-base \
    file \
    ncurses-static \
    libedit-dev \
    libedit-static \
    unzip \
    upx \
 && unzip sqlite-amalgamation-${SQLITE_VERSION}.zip \
 && cd sqlite-amalgamation-${SQLITE_VERSION} \
 && gcc \
    -DHAVE_EDITLINE \
    -DSQLITE_DEFAULT_MEMSTATUS=0 \
    -DSQLITE_DEFAULT_WAL_SYNCHRONOUS=1 \
    -DSQLITE_DQS=0 \
    -DSQLITE_ENABLE_DBSTAT_VTAB \
    -DSQLITE_ENABLE_EXPLAIN_COMMENTS \
    -DSQLITE_ENABLE_FTS5 \
    -DSQLITE_ENABLE_MATH_FUNCTIONS \
    -DSQLITE_ENABLE_STMTVTAB \
    -DSQLITE_LIKE_DOESNT_MATCH_BLOBS \
    -DSQLITE_MAX_EXPR_DEPTH=0 \
    -DSQLITE_OMIT_DECLTYPE \
    -DSQLITE_OMIT_DEPRECATED \
    -DSQLITE_OMIT_LOAD_EXTENSION \
    -DSQLITE_OMIT_PROGRESS_CALLBACK \
    -DSQLITE_OMIT_SHARED_CACHE \
    -DSQLITE_STRICT_SUBTYPE=1 \
    -DSQLITE_THREADSAFE=0 \
    shell.c \
    sqlite3.c \
    -g0 \
    -Os \
    -s \
    -static \
    -v \
    -ledit \
    -lncursesw \
    -lm \
    -o /tmp/sqlite3 \
  && file /tmp/sqlite3 \
  && upx --lzma /tmp/sqlite3 \
  && file /tmp/sqlite3


FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

WORKDIR /root

COPY --from=0 /etc/terminfo ./etc/terminfo
COPY --from=0 /tmp/sqlite3  ./sqlite3


FROM scratch

COPY --from=1 /root /

CMD ["/sqlite3"]
