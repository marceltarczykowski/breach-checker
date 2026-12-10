
## 7.1 Zasoby i OOMKilled

### Zużycie pamięci kontenerów (docker stats):

```
k8s_backend_backend-6486f476f-c989d_default_4c0803c4-4496-456c-9e87-e5849b6aa754_0 83.03MiB / 15.25GiB
k8s_backend_backend-6486f476f-5m96g_default_00005c8a-5aa8-4c00-8748-d55f0d6e3897_0 81.87MiB / 15.25GiB
k8s_db_db-9c8d7b548-tz9px_default_10c5a02f-68af-4411-9cd5-f09dd4efcfa9_0 19.92MiB / 15.25GiB
k8s_log_log-67686c447d-rjr9x_default_75d5bb1b-0af2-4f8e-975f-033a4abdae48_0 39.69MiB / 15.25GiB
k8s_redis_redis-64b9d7575c-d58bm_default_74dcc051-4fe1-41e7-8795-bedd370bc545_0 7.992MiB / 15.25GiB
k8s_frontend_frontend-58c86c6476-mb5qt_default_a8a86dc2-7988-4ef5-b702-85cec080abee_0 12.98MiB / 15.25GiB
```

### Status Podów log z limitem 16Mi:

```
NAME                   READY   STATUS      RESTARTS     AGE
log-6c997d459b-h5zg4   0/1     OOMKilled   1 (3s ago)   6s
log-6c997d459b-h5zg4   0/1     CrashLoopBackOff   1 (11s ago)   16s
log-6c997d459b-h5zg4   1/1     Running            2 (12s ago)   17s
log-6c997d459b-h5zg4   0/1     OOMKilled          2 (13s ago)   18s
```

### Sekcja Last State (kubectl describe):

```
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
      Started:      Thu, 10 Dec 2026 16:03:17 +0100
      Finished:     Thu, 10 Dec 2026 16:03:18 +0100
```

### Wynik sprawdzenia hasła podczas crashy usługi log:

```json
{"found":true}
```

### Wyjaśnienie:

**Requests vs Limits:** Requests określają minimalną ilość zasobów, którą kontener potrzebuje - scheduler umieszcza Pod tylko na węźle mającym tyle wolnych zasobów. Limits to maksymalna granica - przekroczenie limitu pamięci powoduje zabicie procesu przez jądro (OOMKilled), a przekroczenie limitu CPU spowalnia proces (throttling) bez jego zabijania.

**Exit Code 137:** Kod wyjścia 137 oznacza, że proces został zabity przez jądro Linuksa z powodu przekroczenia limitu pamięci (Out Of Memory). Jest to suma 128 + 9, gdzie 9 to sygnał SIGKILL.

**Przekroczenie limitu CPU:** W przeciwieństwie do pamięci, przekroczenie limitu CPU nie zabija procesu - jest on tylko spowalniany (throttling). Kontener nadal działa, ale dostaje mniej czasu procesora, co wydłuża czas przetwarzania żądań.

**Dlaczego strona działała:** Strona działała pomimo ciągłego crashowania usługi log, ponieważ backend obsługuje błędy logowania - gdy usługa log nie odpowiada, backend po prostu kontynuuje działanie bez zapisania logu. Usługa log nie jest na ścieżce krytycznej dla sprawdzania hashy. Backend używa wzorca try-except, więc nieudane logowanie nie przerywa obsługi żądania użytkownika.




## 7.2 Sondy dla log i bazy

### Linie Liveness i Readiness z describe bazy:

```
    Liveness:   tcp-socket :5432 delay=0s timeout=1s period=10s #success=1 #failure=3
    Readiness:  exec [sh -c pg_isready -h localhost -U "$POSTGRES_USER" -d "$POSTGRES_DB"] delay=0s timeout=3s period=5s #success=1 #failure=3
```

### Status Podów podczas startu (kubectl get pods w trakcie):

```
NAME                        READY   STATUS    RESTARTS     AGE
backend-8689bc6fd5-ndrfg    0/1     Running   1 (2s ago)   6s
backend-8689bc6fd5-nqpf8    0/1     Running   1 (2s ago)   6s
db-96df94c88-jn22n          0/1     Running   0            6s
frontend-7b9c765478-hnbp9   1/1     Running   0            6s
log-7f8c7c966d-d8tnq        1/1     Running   0            6s
redis-5cfff54f57-j9kbw      1/1     Running   0            6s
db-96df94c88-jn22n          1/1     Running   0            8s
backend-8689bc6fd5-nqpf8    0/1     Error     1 (6s ago)   10s
backend-8689bc6fd5-ndrfg    0/1     Error     1 (6s ago)   10s
backend-8689bc6fd5-nqpf8    0/1     CrashLoopBackOff   1 (3s ago)   11s
backend-8689bc6fd5-ndrfg    0/1     CrashLoopBackOff   1 (2s ago)   11s
backend-8689bc6fd5-nqpf8    0/1     Running            2 (13s ago)   21s
backend-8689bc6fd5-ndrfg    0/1     Running            2 (12s ago)   21s
backend-8689bc6fd5-nqpf8    1/1     Running            2 (15s ago)   23s
backend-8689bc6fd5-ndrfg    1/1     Running            2 (14s ago)   23s
```

### Wynik count(*) i sprawdzenia skrótu:

```
 count 
-------
    89
(1 row)
```

```json
{"found":false}
```

### Wyjaśnienie:

**Dlaczego backend był restartowany:** Backend był restartowany, ponieważ próbował połączyć się z bazą danych podczas swojego startu, ale baza nie była jeszcze gotowa. Mimo że baza miała sondę readiness, **sonda readiness NIE blokuje startu innych Podów** - ona tylko kontroluje, czy Pod jest dodany do listy endpoints Service. Backend próbował się połączyć, nie udało się (baza jeszcze inicjalizowała dane), więc backend zakończył się błędem i został zrestartowany przez Kubernetes. Dopiero gdy baza była już gotowa (readiness OK), backend mógł się uruchomić pomyślnie.

**Dlaczego dane zniknęły:** Dane dodane w trakcie zajęć (Kot-w-Kapeluszu-2026) zniknęły, ponieważ `kubectl delete -f k8s/` usuwa **wszystkie obiekty** zdefiniowane w manifestach, włącznie z PersistentVolumeClaim `pgdata`. Gdy PVC jest usuwany, StorageClass `hostpath` z polityką `RECLAIM POLICY: Delete` automatycznie usuwa również powiązany PersistentVolume wraz z danymi na dysku. W efekcie nowa baza dostała całkowicie pusty wolumen i init.sql wczytał tylko początkowe 89 skrótów.

**Jak chronić dane przed kubectl delete -f k8s/:**
1. **Usunąć PVC z manifestu k8s/db.yaml** - utworzyć go osobno poleceniem `kubectl apply` i nie usuwać wraz z resztą aplikacji. Wtedy `kubectl delete -f k8s/` nie dotknie PVC.
2. **Użyć polityki Retain w StorageClass** - zmienić domyślną klasę lub utworzyć własną z `reclaimPolicy: Retain`, dzięki czemu usunięcie PVC nie usuwa PV i danych (trzeba je potem usunąć ręcznie, gdy już nie są potrzebne).


## 7.3 ConfigMap a działające Pody

### Wynik printenv przed rollout restart:

```
http://log:5001/log
```

### Wynik printenv po rollout restart:

```
http://log:5999/log
```

### Wynik curl z czasem:

```json
{"found":true} czas: 1.032950s
```

### Linia z logów backendu:

```
log: usługa niedostępna - odpowiadam bez zapisu próby
```

### Wyjaśnienie:

**Dlaczego po apply ConfigMap backend miał starą wartość:** Zmienne środowiskowe są ustawiane przy **starcie kontenera** - pobierane z ConfigMap i przekazywane do procesu. Gdy ConfigMap jest aktualizowany w klastrze (`kubectl apply`), istniejące kontenery **nie są automatycznie restartowane** i nie pobierają na nowo zmiennych. Działające Pody zachowują wartości zmiennych z momentu swojego utworzenia. Kubernetes nie „wstrzykuje" nowych wartości do działających procesów.

**Co robi rollout restart:** `kubectl rollout restart` tworzy nowe Pody z tym samym wzorem (spec), ale **bez zmiany obrazu**. Uruchamia rolling update, który stopniowo zastępuje stare Pody nowymi - nowe Pody pobierają aktualne wartości z ConfigMap przy swoim starcie. **Nie tworzy nowej rewizji w historii** - w `kubectl rollout history` liczba rewizji pozostaje taka sama, ponieważ spec.template (wzór Poda) się nie zmienił. To restart bez zmiany konfiguracji.

**Dlaczego odpowiedź trwała około sekundy dłużej:** Odpowiedź trwała około 1 sekundy, ponieważ backend próbował połączyć się z usługą log na błędnym porcie (5999 zamiast 5001). Połączenie nie udało się - najprawdopodobniej po **timeout połączenia** (connection timeout). Dopiero po wyczerpaniu czasu oczekiwania backend wykonał obsługę błędu (try-except) i zwrócił wynik bez logowania. Normalnie odpowiedź jest szybka, ale nieudane połączenie sieciowe dodaje opóźnienie równe czasowi timeout.
