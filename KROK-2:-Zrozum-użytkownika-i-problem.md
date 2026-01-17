**Faza:** Problem Discovery & Definition
**Status:** Zakończono (Dane zweryfikowane prototypem)

<img width=100% height=50% alt="Diagram przepływu użytkownika od logowania do analizy" src="https://github.com/user-attachments/assets/b30c9286-08af-474a-8abe-2f4a9f74cc5b" />

## Cel

Wydestylować z badań i person dominujące problemy użytkowników oraz przetłumaczyć je na konkretne scenariusze użycia (User Stories), które są realizowane przez obecną architekturę systemu (AI Backend + Streamlit Frontend).
**Efekt:** Zdefiniowany zakres MVP realizowany w kodzie.

## Źródła

* **Kod źródłowy:** Analiza endpointów `analysis.py`, `chat.py`, `patients.py`.
* **Persony (Figma):** Dane jakościowe dotyczące potrzeb lekarzy i pacjentów.
* **Prototyp:** Wnioski z testów interfejsu Streamlit.

---

## Podsumowanie Kontekstu

Głównym użytkownikiem systemu jest **Lekarz (Dr Marek)**, który zmaga się z presją czasu i nadmiarem danych. Pacjent (**Maria**) oczekuje szybkiej i zrozumiałej diagnozy.
Obecny proces diagnostyczny jest rozproszony: lekarz musi oglądać zdjęcia RTG w jednym systemie, pisać notatki w drugim i tłumaczyć je pacjentowi ustnie. Powoduje to błędy, opóźnienia i stres.
System AI Diagnostic Assistant integruje te kroki w jeden przepływ: **Analiza Obrazu -> Generowanie Raportu -> Konwersacja z AI**.

---

## Pain Points (Zidentyfikowane Problemy)

### 1. Czasochłonna wstępna analiza obrazowa

* **Problem:** Manualna ocena zdjęć RTG zajmuje cenny czas wizyty.
* **Rozwiązanie w kodzie:** Moduł `image_analysis.py` (TorchXRayVision) automatycznie wykrywa patologie w kilka sekund.

### 2. Trudność w interpretacji dla pacjenta

* **Problem:** Pacjenci nie rozumieją medycznego żargonu w opisach badań.
* **Rozwiązanie w kodzie:** Moduł `report_generation.py` (LLM) generuje zrozumiałe podsumowania, a `chat.py` pozwala dopytać o szczegóły.

### 3. Rozproszenie danych medycznych

* **Problem:** Historia choroby, alergie i wyniki badań są w różnych miejscach.
* **Rozwiązanie w kodzie:** Scentralizowana baza PostgreSQL (`patients` table) przechowująca profil medyczny, historię leków i wyniki w formacie JSONB.

### 4. Brak kontekstu przy podejmowaniu decyzji

* **Problem:** Systemy diagnostyczne dają suchy wynik bez uwzględnienia chorób przewlekłych pacjenta.
* **Rozwiązanie w kodzie:** Endpoint `/analyze/` łączy wynik z obrazu z danymi z profilu pacjenta (`chronic_diseases`), tworząc spersonalizowany raport.

---
## Persony i Grupa Docelowa
Poniżej przedstawiono profile typowych użytkowników systemu, opracowane na etapie analizy.

<img width=10% height=5% alt="Anna" src="https://github.com/user-attachments/assets/7fb13f3e-6a8f-4844-a224-7fe2708711e8" />
*Profil głównego użytkownika - Radiolog Anna

<img width=10% height=5% alt="Joanna" src="https://github.com/user-attachments/assets/e82c2005-4076-49e5-98a2-0da4e6242822" />
*Profil odbiorcy wyników - Pacjentka Joanna

---


## Scenariusze Użycia (User Stories)

Poniższe scenariusze odpowiadają bezpośrednio zaimplementowanym funkcjom w aplikacji.

### Scenariusz A — Lekarz wykonuje szybki triage (Analiza RTG)

**Aktor:** Lekarz
**Kontekst:** Pacjent zgłasza się z bólem w klatce piersiowej. Lekarz posiada plik RTG.
**Akcja:** Lekarz wgrywa zdjęcie w zakładce "Analiza" i wprowadza objawy.
**Wynik systemu:**

1. Backend zwraca mapę cieplną (Heatmap) wskazującą obszar zmiany.
2. Wyświetla procentowe prawdopodobieństwo patologii (np. Pneumonia: 85%).
**Wartość:** Natychmiastowe potwierdzenie przypuszczeń lekarza, skrócenie czasu diagnozy.

> **UX Note:** Podczas analizy obrazu (która może trwać od 5 do 15 sekund na CPU),
> system wyświetla **pasek postępu (Progress Bar)** oraz komunikaty statusowe
> (np. *"Ładowanie modelu...", "Segmentacja obrazu..."*).
> Zapobiega to wrażeniu "zamrożenia" aplikacji i informuje użytkownika o czasie oczekiwania.

<img width=100% height=50% alt=" (Wynik analizy obrazowej z wizualizacją Heatmap)" src="https://github.com/user-attachments/assets/dea92b3c-6c15-434a-8635-a674b834e98d" />


### Scenariusz B — Wyjaśnienie diagnozy pacjentowi (AI Chat)

**Aktor:** Lekarz (w imieniu Pacjenta)
**Kontekst:** Wynik analizy jest gotowy, ale pacjent ma pytania dotyczące dalszego leczenia.
**Akcja:** Użytkownik przechodzi do zakładki "Chat" i zadaje pytanie: "Co oznacza ten wynik dla pacjenta z cukrzycą?".
**Wynik systemu:** Asystent AI, mając kontekst analizy (`analysis_id`), generuje spersonalizowaną odpowiedź uwzględniającą historię chorób.
**Wartość:** Zrozumiała komunikacja, zwiększenie zaufania pacjenta, oszczędność czasu na tłumaczenie.

<img width=100% height=50% alt="Okno czatu z asystentem AI wyjaśniającym diagnozę" src="https://github.com/user-attachments/assets/b83d7ebf-9fb1-4890-a0ce-1deead5e3824" />


### Scenariusz C — Zarządzanie kartoteką pacjenta (CRUD)

**Aktor:** Lekarz
**Kontekst:** Przychodzi nowy pacjent z historią alergii.
**Akcja:** Lekarz tworzy profil w Dashboardzie, dodając listę leków i alergii.
**Wynik systemu:** Dane zostają zapisane w bazie PostgreSQL i są automatycznie pobierane przy każdej kolejnej analizie.
**Wartość:** Bezpieczeństwo danych i ciągłość leczenia.

<img width=100% height=50% alt="Widok kartoteki pacjentów w systemie" src="https://github.com/user-attachments/assets/d281df0d-d2f3-401d-91f1-0821edacb792" />

---

## Hipotezy Wartości (Weryfikowane przez MVP)

### H1 — Automatyzacja opisu (Raport LLM)

Jeśli system wygeneruje wstępny opis badania w < 5 sekund, czas administracyjny lekarza skróci się o 30%.
*Status:* Zaimplementowano w `report_generation.py`.

### H2 — Wsparcie wizualne (Grad-CAM)

Jeśli system wskaże obszar chorobowy na zdjęciu (Heatmap), pewność diagnostyczna lekarza (szczególnie młodszego stażem) wzrośnie.
*Status:* Zaimplementowano w `image_analysis.py`.

### H3 — Interaktywność (Chat Context)

Jeśli lekarz może "rozmawiać" z dokumentacją medyczną, szybciej znajdzie korelacje między objawami a historią pacjenta niż przy ręcznym przeglądaniu papierów.
*Status:* Zaimplementowano w `chat.py` z obsługą historii w Redis/DB.

---

## Wymagania Niefunkcjonalne (Technical Constraints)

Zdefiniowane na podstawie obecnej architektury kodu:

1. **Bezpieczeństwo Danych:** Dostęp do danych pacjenta tylko dla autoryzowanych użytkowników (JWT Auth Middleware).
2. **Skalowalność:** System musi obsługiwać asynchroniczne zapytania (FastAPI + AsyncPG), aby analiza obrazu nie blokowała interfejsu.
3. **Czas Odpowiedzi:** Generowanie wyniku analizy obrazu nie może przekraczać 10 sekund (wymuszone przez timeouty HTTP).
4. **Separacja Odpowiedzialności:** Frontend nie przetwarza danych medycznych, służy jedynie do prezentacji (Logic in Backend).

![ (server's logs)](https://github.com/user-attachments/assets/07e386b4-d854-4822-9368-22c74f1053b9)


---

## Cytaty z Badań (Uzasadnienie UX)

> "Najgorsze jest przekopywanie się przez stare wyniki, żeby sprawdzić, czy pacjent miał już podobne objawy."
> — **Dr Marek (Persona Lekarza)** -> *Rozwiązane przez: Centralna Baza Pacjentów*

> "Chcę po prostu wiedzieć, czy to zapalenie płuc, czy nie, bez czekania 3 dni na opis radiologa."
> — **Pacjent z SOR** -> *Rozwiązane przez: Szybka Analiza AI*

> "Potrzebuję narzędzia, które nie tylko daje wynik, ale wyjaśnia dlaczego."
> — **Student Medycyny** -> *Rozwiązane przez: Czat z Asystentem i Heatmapy*