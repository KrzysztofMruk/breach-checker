Zadanie 1:
False:
2026-11-26 16:25:15
2026-11-26 16:28:15
8
2026-11-26 16:28:30
8
2026-11-26 16:28:45
8
2026-11-26 16:29:00
8
2026-11-26 16:29:15
9
2026-11-26 16:29:30
12
2026-11-26 16:29:45
12
2026-11-26 16:30:00
12
2026-11-26 16:30:15
12
True:
2026-11-26 16:25:15
2026-11-26 16:28:00
2
2026-11-26 16:28:15
2
2026-11-26 16:28:30
2
2026-11-26 16:28:45
2
2026-11-26 16:29:00
2
2026-11-26 16:29:15
3
2026-11-26 16:29:30
4
2026-11-26 16:29:45
4
2026-11-26 16:30:00
4
2026-11-26 16:30:15
4

Etykieta licznika to tylko found, bo hash_prefix mógłby ujawniać informacje o sprawdzanych hasłach. Użycie hash_prefix tworzyłoby też wiele szeregów czasowych, zwiększając obciążenie Prometheusa. Po docker compose up -d --build log licznik zaczyna od zera, ponieważ przebudowa i ponowne uruchomienie usługi tworzą nowy proces, a licznik jest przechowywany w pamięci.

Zadanie 2:
https://github.com/KrzysztofMruk/breach-checker/actions/runs/45859081186

Run docker compose logs log | grep "'"
time="2026-11-26T16:29:59Z" level=warning msg="The \"GRAFANA_PASSWORD\" variable is not set. Defaulting to a blank string."
log-1 | log: {'time': '2026-11-26T16:29:59+00:00', 'hash_prefix': '7c4a8', 'found': True}

Test sprawdza log usługi log, aby potwierdzić, że próba została zapisana także przez tę usługę, niezależnie od poprawnej odpowiedzi backendu.

Zadanie 3:
Wyniki curl: False, False, True, True
TTL: 214, DEL: 1
check: hash=bc454... cache=hit
check: hash=bc454... cache=miss
check: hash=bc454... cache=niedostępny

Backend zwracał false, bo w Redisie miał zapamiętany wcześniejszy wynik na 300 sekund, mimo że skrót został już dodany do bazy. Można temu zapobiec, unieważniając klucz cache po zmianie bazy albo skracając TTL. Po zatrzymaniu Redisa sprawdzanie nadal działa, bo backend przechwytuje błąd połączenia i odpytuje bazę. Bez except redis.RedisError żądanie zakończyłoby się błędem zamiast zwrócić wynik.
