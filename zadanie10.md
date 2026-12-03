Zad. 1
PS PS C:\Users\kmspo\wirtualizacja\breach-checker> kubectl logs backend-69db88c886-4fdd4 --previous
Error from server (BadRequest): previous terminated container "backend" in pod "backend-69db88c886-4fdd4" not found

PS C:\Users\kmspo\wirtualizacja\breach-checker> kubectl exec deploy/backend -- id
uid=999(appuser) gid=999(appuser) groups=999(appuser)
PS C:\Users\kmspo\wirtualizacja\breach-checker> kubectl exec deploy/backend -- touch /etc/test
touch: cannot touch '/etc/test': Read-only file system
command terminated with exit code 1
PS C:\Users\kmspo\wirtualizacja\breach-checker> kubectl exec deploy/backend -- touch /tmp/test
PS C:\Users\kmspo\wirtualizacja\breach-checker> kubectl exec deploy/backend -- grep CapEff /proc/1/status
CapEff: 0000000000000000
PS C:\Users\kmspo\wirtualizacja\breach-checker> kubectl exec deploy/log -- touch /app/test
touch: cannot touch '/app/test': Read-only file system
command terminated with exit code 1

W Compose read_only: true odpowiada securityContext.readOnlyRootFilesystem: true, tmpfs: /tmp — montowaniu /tmp z emptyDir o medium: Memory, cap_drop: [ALL] — capabilities.drop: ["ALL"], a no-new-privileges:true — allowPrivilegeEscalation: false. Podczas aktualizacji Deployment tworzy nowe Pody, a stare pozostawia, dopóki nowe nie będą gotowe, więc działające repliki mogą nadal obsługiwać stronę; CapEff: 0000000000000000 oznacza, że proces nie ma żadnych efektywnych uprawnień Linux capabilities.


Zadanie 2:
PS C:\Users\kmspo\wirtualizacja\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":false}
PS C:\Users\kmspo\wirtualizacja\breach-checker> kubectl exec deploy/db -- psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1
PS C:\Users\kmspo\wirtualizacja\breach-checker> kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
1
PS C:\Users\kmspo\wirtualizacja\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}
PS C:\Users\kmspo\wirtualizacja\breach-checker> kubectl exec deploy/db -- sh -c 'PGPASSWORD="$POSTGRES_PASSWORD" psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT count(*) FROM leaked_hashes;"'
--
(1 row)

PS C:\Users\kmspo\wirtualizacja\breach-checker> kubectl logs -l app=backend --prefix --tail 5 |
>>   Select-String 'check: hash=bc454'

[pod/backend-69db88c886-4fdd4/backend] check: hash=bc454... cache=miss
[pod/backend-69db88c886-rxn96/backend] check: hash=bc454... cache=miss

PS C:\Users\kmspo\wirtualizacja\breach-checker> kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
1
PS C:\Users\kmspo\wirtualizacja\breach-checker> $body = @{ hash = 'bc45408273d7e1914b741c3407b0b559764f7876' } | ConvertTo-Json
PS C:\Users\kmspo\wirtualizacja\breach-checker> Invoke-RestMethod -Uri http://localhost:8080/api/check -Method Post -ContentType 'application/json' -Body $body

found
-----
 True

Po usunięciu Poda bazy emptyDir z danymi zniknął razem z nim. Nowa replika utworzyła pustą bazę i ponownie wykonała init.sql, który zaimportował skrót, dlatego backend zwrócił true. W Compose wolumen nazwany pgdata przetrwa zwykłe docker compose down i up, więc dane pozostają, a init.sql nie uruchamia się ponownie na już zainicjalizowanym katalogu danych.


Zad. 3
PS C:\Users\kmspo\wirtualizacja\breach-checker> kubectl exec deploy/frontend -- nslookup backend
Server:         10.96.0.10
Address:        10.96.0.10:53

[pod/backend-69db88c886-9n9bt/backend] check: hash=db8e5... cache=miss
[pod/backend-69db88c886-rxn96/backend] check: hash=b0399... cache=miss
[pod/backend-69db88c886-4fdd4/backend] check: hash=7c4a8... cache=miss

Po wykonaniu apply działają 2 Pody (backend-69db88c886-4fdd4 i backend-69db88c886-9n9bt).

Wynik zapytania:
{"found":true}
 czas: 0.027481s

Przy trzech replikach nslookup backend zwraca jeden stały adres ClusterIP obiektu Service (w przeciwieństwie do trzech adresów kontenerów w Docker Compose), dzięki czemu kube-proxy automatycznie rozdziela ruch na nowe Pody bez konieczności restartu frontendu. Polecenie kubectl apply przywróciło 2 repliki, ponieważ źródłem prawdy o stanie pożądanym jest plik manifestu k8s/backend.yaml, a zatrzymanie log nie spowolniło odpowiedzi, bo jego Service pozostał w DNS klastra i połączenie zostało natychmiast odrzucone zamiast czekać na timeout.