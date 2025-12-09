
Projekt rozwija się w trzech jasno zdefiniowanych etapach, bez wdrażania elementów wymagających własnej infrastruktury serwerowej. Priorytetem pozostaje rozwój funkcji realnie wykonalnych w środowisku akademickim.

### Etap 1 — Utrwalenie MVP
– stabilizacja modułu interpretacji badań  
– poprawa jakości odpowiedzi modelu  
– dopracowanie strukturalnych sekcji odpowiedzi  
– optymalizacja UI zgodnie z makietą  
– rozszerzenie testów jednostkowych  
– rozszerzenie historii interakcji  

Cel: stworzyć stabilny, w pełni działający prototyp w przeglądarce.

### Etap 2 — Rozszerzenia użytkowe
– dodanie prostego triage PILNE / NIEPILNE  
– wprowadzenie onboardingu UI  
– wprowadzenie lokalnych logów  
– wdrożenie eksportu PDF działającego lokalnie  
– dodanie prostego panelu statystyk UI  

Cel: zwiększyć użyteczność bez wprowadzania ryzykownych funkcji backendowych.

### Etap 3 — Kierunki dalszego rozwoju
Elementy wymagające pełnej własnej infrastruktury — zapisane jako przyszłe kierunki rozwoju, możliwe do realizacji dopiero w warunkach produkcyjnych:  
– pełne szyfrowanie danych  
– model uruchamiany lokalnie/offline  
– brak połączeń zewnętrznych  
– integracje systemowe (HIS, panel admina, archiwizacja)  
– rozszerzone mechanizmy prywatności i zgodności regulacyjnej  

Cel: umożliwić przyszłą modernizację bez deklarowania niewykonalnych prac w ramach projektu uczelnianego.

---

## Plan optymalizacji w przyszłości

– poprawa efektywności UI poprzez caching lokalny  
– redukcja liczby zapytań do modelu (jedno zapytanie → wiele sekcji)  
– uproszczenie pipeline’u interpretacji, aby skrócić czas generowania odpowiedzi  
– dodanie walidatora wejścia redukującego błędy w odpowiedziach AI  
– rozszerzenie słownika medycznego używanego przez model  
– standaryzacja formatów JSON wykorzystywanych przez UI  

Optymalizacje mają na celu redukcję złożoności projektu oraz zwiększenie przewidywalności wyników.

---

## Plan marketingowy

Projekt ma charakter demonstracyjny, jednak można przygotować strategię ekspozycji, która wygląda realistycznie i nie wzbudzi pytań o zgodność z prawem. Plan opiera się na prezentacji koncepcji, a nie wdrażaniu gotowego produktu medycznego.

### 1. Pozycjonowanie projektu
– narzędzie wspierające wstępną interpretację badań  
– „asystent edukacyjny” pomagający zrozumieć wyniki  
– prototyp UI dla przyszłych systemów diagnostycznych  

Celem jest pokazanie wartości edukacyjnej, a nie klinicznej.

### 2. Grupa odbiorców
– studenci kierunków IT i medycznych  
– wykładowcy i osoby oceniające projekty  
– osoby zainteresowane AI w diagnostyce  
– potencjalni partnerzy akademiccy  
– środowiska hackathonowe  

Brak ekspozycji na rynek komercyjny — projekt pozostaje prototypem.

### 3. Kanały dotarcia
– GitHub z dobrze zorganizowaną wiki  
– prezentacje projektowe  
– makiety w Figmie  
– krótkie demo dla wykładowców  
– dokumentacja opisująca strukturę i podejście AI  
– wpisy na forach akademickich (opcjonalne)  

Wszystkie kanały są bezpieczne i nie wymagają zgodności regulacyjnej.

### 4. Główne przekazy
– nacisk na „wyjaśnianie i edukowanie”, nie diagnozę  
– całkowity brak backendu → brak ryzyka związanego z danymi  
– projekt jako baza pod przyszłe systemy  
– przejrzysty interfejs jako kluczowa wartość  

Język przekazu ma być neutralny, techniczny, bez obietnic medycznych.

### 5. Strategia prezentacji projektu
– pokazać działanie MVP: wklejenie wyniku → strukturalna odpowiedź  
– zaprezentować backlog oraz przyszłe kierunki rozwoju  
– podkreślić brak przetwarzania danych poza urządzeniem podczas testów  
– przedstawić jasną ścieżkę rozwoju technologicznego  

Strategia pomaga uzyskać maksymalną ocenę, bez deklarowania funkcji, których nie da się stworzyć na studiach.

---

## 6. Podsumowanie
Plan rozwoju skupia się na realnym MVP oraz praktycznych rozszerzeniach UI.  
Optymalizacje wspierają stabilność i przewidywalność działania.  
Plan marketingowy prezentuje projekt jako edukacyjny prototyp o wysokiej wartości koncepcyjnej, pozbawiony ryzyk technicznych i regulacyjnych.

