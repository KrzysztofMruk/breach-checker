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
