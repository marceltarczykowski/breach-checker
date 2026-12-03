1.
 kubectl get pods -l app=backend                
NAME                      READY   STATUS   RESTARTS        AGE
backend-fd448cb59-q79fx   0/1     Error    6 (3m14s ago)   6m7s
backend-fd448cb59-vrvlc   0/1     Error    6 (2m59s ago)   6m6s

FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']

kubectl exec deploy/backend -- id
uid=999(appuser) gid=999(appuser) groups=999(appuser)

kubectl exec deploy/backend -- touch /etc/test
touch: cannot touch '/etc/test': Read-only file system
command terminated with exit code 1

kubectl exec deploy/backend -- touch /tmp/test
brak


kubectl exec deploy/backend -- grep CapEff /proc/1/status
CapEff: 0000000000000000

kubectl exec deploy/log -- touch /app/test
touch: cannot touch '/app/test': Read-only file system
command terminated with exit code 1

Klucz read_only z docker-compose.yml odpowiada polu readOnlyRootFilesystem w securityContext, a tmpfs odpowiada wolumenowi emptyDir z medium: Memory montowanemu w /tmp.

Strona działała, ponieważ Deployment przy zmianie wzoru Poda nie usuwa automatycznie starych Podów – dopiero gdy ręcznie je usuniesz lub skalujesz, wtedy tworzy nowe z nową konfiguracją, a stare Pody z działającym kontenerem nadal obsługiwały ruch przez Service.

CapEff: 0000000000000000 oznacza, że proces ma zero efektywnych uprawnień (capabilities) – wszystkie zostały usunięte przez drop: ["ALL"], co maksymalnie ogranicza możliwości kontenera do wykonywania operacji systemowych wymagających specjalnych uprawnień.

#2.
'{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}

kubectl exec deploy/db -- psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1

kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
0
kubectl get pods -l app=db
NAME                 READY   STATUS    RESTARTS   AGE
db-99dccd974-7klz7   1/1     Running   0          98s

'{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}

kubectl exec deploy/db -- psql -U breach -d breachdb -c "SELECT count(*) FROM leaked_hashes;"
 count 
-------
    89
(1 row)

[pod/backend-69db88c886-hvkqh/backend] check: hash=7c4a8... cache=hit


kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
0

'{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}



3.
kubectl exec deploy/frontend -- nslookup backend
Server:         10.96.0.10
Address:        10.96.0.10:53

** server can't find backend.svc.cluster.local: NXDOMAIN

Name:   backend.default.svc.cluster.local
Address: 10.108.141.13


** server can't find backend.cluster.local: NXDOMAIN

** server can't find backend.svc.cluster.local: NXDOMAIN

** server can't find backend.cluster.local: NXDOMAIN

command terminated with exit code 1


[pod/backend-69db88c886-9g8sz/backend] check: hash=7c4a8... cache=hit
[pod/backend-69db88c886-lrvrk/backend] check: hash=7c4a8... cache=hit
[pod/backend-69db88c886-6825r/backend] check: hash=7c4a8... cache=hit

po apply 2 Pody

curl.exe -s -o NUL -w "czas: %{time_total}s`n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{\"hash\":\"7c4a8d09ca3762af61e59520943dc26494f8941b\"}'
czas: 0.007449s


Polecenie nslookup backend zwraca tylko jeden stały, wirtualny adres IP obiektu Service typu ClusterIP, podczas gdy w Docker Compose przy --scale backend=3 wewnętrzny DNS zwracał trzy osobne adresy IP poszczególnych kontenerów. Frontendu nie trzeba było restartować, ponieważ Nginx kieruje ruch na stały adres IP serwisu backend, a za dynamiczne rozdzielanie żądań pomiędzy aktualnie dostępne Pody odpowiada mechanizm sieciowy klastra (kube-proxy). Użycie kubectl apply przywróciło 2 repliki, ponieważ jedynym źródłem prawdy o stanie pożądanym w podejściu deklaratywnym są pliki manifestów YAML, a wcześniejsze kubectl scale zmieniło tę wartość jedynie tymczasowo w klastrze. Gdy usługa log została przeskalowana do zera, jej nazwa nie zniknęła z wewnętrznego DNS klastra (obiekt Service nadal istniał, tylko miał pustą listę docelowych Podów). Dzięki temu połączenie od backendu było natychmiast odrzucane (Connection refused) w ułamku sekundy, zamiast wisieć przez kilka sekund na wielokrotnym odpytywaniu DNS o nieistniejącą nazwę, jak miało to miejsce po docker compose stop log.