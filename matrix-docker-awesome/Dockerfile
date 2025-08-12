# Build Container Image
FROM alpine as cmatrixbuilder
WORKDIR cmatrix
RUN apk update --no-cache && \
    apk add git autoconf automake alpine-sdk ncurses-dev ncurses-static && \
    git clone https://github.com/spurin/cmatrix.git . && \
    autoreconf -i && \
    mkdir -p /usr/lib/kbd/consolefonts /usr/share/consolefonts && \
    ./configure LDFLAGS="-static" && \
    make

# cmatrix Container Image
FROM alpine
LABEL org.opencontainers.image.authors="Aditya" 
RUN apk update --no-cache && \
    apk add ncurses-terminfo-base && \
    adduser -g "Aditya" -s /usr/sbin/nologin -D -H Aditya
COPY --from=cmatrixbuilder /cmatrix/cmatrix /cmatrix
USER Aditya
ENTRYPOINT ["./cmatrix"]
CMD ["-b"]