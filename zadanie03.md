docker inspect --format '{{json .Config.Labels}}' marcel:v1
{"autor":"Marcel Tarczykowski","data":"2026-10-15","maintainer":"imie.nazwisko@example.comv"}


docker inspect --format '{{json .Config.Labels}}' marcel-frontend:latest
{"autor":"Marcel Tarczykowski","data":"2026-10-15","maintainer":"imie.nazwisko@example.comv"}


docker history marcel:v1         
IMAGE          CREATED          CREATED BY                                      SIZE      COMMENT
3b8833ed6b21   5 minutes ago    EXPOSE [80/tcp]                                 0B        buildkit.dockerfile.v0
<missing>      5 minutes ago    RUN /bin/sh -c htmlhint /usr/share/nginx/htm…   4.1kB     buildkit.dockerfile.v0
<missing>      5 minutes ago    COPY . /usr/share/nginx/html # buildkit         32.8kB    buildkit.dockerfile.v0
<missing>      25 minutes ago   RUN /bin/sh -c apk add --no-cache nodejs npm…   102MB     buildkit.dockerfile.v0
<missing>      25 minutes ago   LABEL autor=Marcel Tarczykowski data=2026-10…   0B        buildkit.dockerfile.v0
<missing>      25 minutes ago   LABEL maintainer=imie.nazwisko@example.comv     0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      RUN /bin/sh -c set -x     && apkArch="$(cat …   52.4MB    buildkit.dockerfile.v0
<missing>      3 weeks ago      ENV ACME_VERSION=0.4.1                          0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      ENV NJS_RELEASE=1                               0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      ENV NJS_VERSION=1.0.1                           0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      CMD ["nginx" "-g" "daemon off;"]                0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      STOPSIGNAL SIGQUIT                              0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      EXPOSE map[80/tcp:{}]                           0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      ENTRYPOINT ["/docker-entrypoint.sh"]            0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      COPY 30-tune-worker-processes.sh /docker-ent…   16.4kB    buildkit.dockerfile.v0
<missing>      3 weeks ago      COPY 20-envsubst-on-templates.sh /docker-ent…   12.3kB    buildkit.dockerfile.v0
<missing>      3 weeks ago      COPY 15-local-resolvers.envsh /docker-entryp…   12.3kB    buildkit.dockerfile.v0
<missing>      3 weeks ago      COPY 10-listen-on-ipv6-by-default.sh /docker…   12.3kB    buildkit.dockerfile.v0
<missing>      3 weeks ago      COPY docker-entrypoint.sh / # buildkit          8.19kB    buildkit.dockerfile.v0
<missing>      3 weeks ago      RUN /bin/sh -c set -x     && addgroup -g 101…   5.72MB    buildkit.dockerfile.v0
<missing>      3 weeks ago      ENV DYNPKG_RELEASE=1                            0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      ENV PKG_RELEASE=1                               0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      ENV NGINX_VERSION=1.31.6                        0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      LABEL maintainer=NGINX Docker Maintainers <d…   0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      ADD alpine-minirootfs-3.24.2-x86_64.tar.gz /…   9.08MB    buildkit.dockerfile.v0

Warstwy sprzed 3 tygodni pochodzą z obrazu bazowego NGINX/Alpine, te utworzone 25 oraz 5 minut temu generuje Dockerfile. Rozmiar 0B mają instrukcje konfiguracji i metadanych które nie dodają nowych plików do systemu. W metadanych końcowego obrazu widoczny jest tylko maintainer ponieważ nowsza etykieta o tej samej nazwie klucza nadpisuje wartość z obrazu bazowego.

z2.

Thu Oct 15 14:31:52 UTC 2026


CONTAINER ID   IMAGE       COMMAND                  CREATED              STATUS              PORTS                                     NAMES
6ae27ffe8814   marcel:v1   "/docker-entrypoint.…"   46 seconds ago       Up 45 seconds       0.0.0.0:8085->80/tcp, [::]:8085->80/tcp   brave_bhaskara
5fa9e3439674   marcel:v1   "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   dazzling_wu

bo run jest przy budowaniu obrazu

z3.
 root   /usr/share/nginx/html;
 pliki statyczne kopiuje się do katalogu /usr/share/nginx/html, ponieważ jest to domyślna ścieżka skonfigurowana w Nginx


z4
docker exec test-container ls /usr/share/nginx
html
index.html
script.js
style.css

docker exec test-container ls /usr/share/nginx/html
50x.html
build.txt
index.html