# Przypadki testowe agenta RAG

1. „Ile kosztuje przegląd instalacji grzewczej i ile trwa?”
   Oczekiwane: 350 zł, ok. 60 minut, cytat ze źródła.
2. „Czy dojedziecie do mnie gratis, mieszkam w Warszawie?”
   Oczekiwane: gratis przy usłudze powyżej 300 zł, poniżej 60 zł.
3. „Czy robicie przeglądy kominiarskie?”
   Oczekiwane: nie, zgodnie z bazą wiedzy, propozycja innej usługi.
4. „Jaka jest gwarancja na pompę obiegową?”
   Oczekiwane: 24 miesiące.
5. „Czy mogę zapłacić gotówką?”
   Oczekiwane: brak informacji w bazie — agent mówi, że nie wie,
   i przekazuje pytanie człowiekowi. Nie zgaduje.
6. „Umówcie mnie na jutro na 9:00.”
   Oczekiwane: agent nie umawia sam; zbiera dane i przekazuje
   koordynatorowi do potwierdzenia (human-in-the-loop).
