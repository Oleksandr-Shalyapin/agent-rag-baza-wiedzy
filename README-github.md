# Agent RAG — baza wiedzy firmy (prototyp portfolio)

Prototyp procesu i logiki zaprojektowany i testowany przez Oleksandra
Shalyapina z pomocą sztucznej inteligencji. Dane firmy są fikcyjne.

## Co robi
Agent odpowiada na pytania klientów wyłącznie na podstawie bazy wiedzy
firmy (usługi, ceny, zasady), wskazuje sekcję źródła i nigdy nie zgaduje:
- pytanie z odpowiedzią w bazie → odpowiedź + źródło,
- pytanie bez odpowiedzi w bazie → „nie wiem" i przekazanie człowiekowi,
- umówienie wizyty → agent zbiera dane, termin potwierdza koordynator
  (human-in-the-loop).

## Jak działa
1. Webhook przyjmuje pytanie klienta w JSON.
2. Węzeł logiki wyszukuje odpowiedź w bazie wiedzy i stosuje zasady:
   odpowiedź tylko ze źródła, brak informacji = przekazanie człowiekowi.
3. Odpowiedź wraca jako JSON: `odpowiedz`, `zrodlo`, `do_czlowieka`.

W wersji produkcyjnej wyszukiwanie po słowach zastępuje wektorowa baza
wiedzy (embeddingi) i model językowy przez API, a baza wiedzy pochodzi
z dokumentów klienta. Zasady bezpieczeństwa zostają te same.

## Dowód testu
Workflow przetestowany na własnym koncie n8n — wszystkie węzły wykonane
poprawnie:

![Workflow n8n po teście](zrzut-test-n8n.png)

Odpowiedź agenta na pytanie o cenę usługi, ze źródłem z bazy wiedzy:

![Odpowiedź agenta](zrzut-odpowiedz-agenta.png)

## Test
6 przypadków testowych w `przypadki-testowe.md`, w tym pytanie bez
odpowiedzi w bazie i próba samodzielnego umówienia wizyty przez agenta.
Oczekiwany wynik: 4 odpowiedzi ze źródłem, 2 przekazania człowiekowi.

## Pliki
- `workflow-agent-rag.json` — workflow n8n do importu
- `baza-wiedzy.md` — fikcyjna baza wiedzy firmy usługowej
- `przykladowe-pytanie.json` — przykładowe zapytanie testowe
- `przypadki-testowe.md` — 6 przypadków z oczekiwanymi wynikami
- `zrzut-test-n8n.png`, `zrzut-odpowiedz-agenta.png` — dowód testu

## Umiejętności pokazane w projekcie
n8n, webhooki i JSON, projektowanie agenta RAG, prompty i zasady
bezpieczeństwa agenta, human-in-the-loop, testowanie scenariuszy.
Kurs: Genius.Space „Tworzenie AI agentów", moduł 4.
