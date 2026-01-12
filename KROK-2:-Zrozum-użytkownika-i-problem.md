# KROK 2: Analiza Problemów i Scenariusze Użycia

**Faza:** Problem Discovery & Definition
**Status:** Zakończono (Dane zweryfikowane prototypem)

> **[СКРИНШОТ: Диаграмма или схема процесса "От проблемы к решению"]**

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

> **[СКРИНШОТ: Интерфейс анализа с загруженным снимком и результатами (Heatmap)]**

### Scenariusz B — Wyjaśnienie diagnozy pacjentowi (AI Chat)

**Aktor:** Lekarz (w imieniu Pacjenta)
**Kontekst:** Wynik analizy jest gotowy, ale pacjent ma pytania dotyczące dalszego leczenia.
**Akcja:** Użytkownik przechodzi do zakładki "Chat" i zadaje pytanie: "Co oznacza ten wynik dla pacjenta z cukrzycą?".
**Wynik systemu:** Asystent AI, mając kontekst analizy (`analysis_id`), generuje spersonalizowaną odpowiedź uwzględniającą historię chorób.
**Wartość:** Zrozumiała komunikacja, zwiększenie zaufania pacjenta, oszczędność czasu na tłumaczenie.

> **[СКРИНШОТ: Окно чата с ответом бота на медицинский вопрос]**

### Scenariusz C — Zarządzanie kartoteką pacjenta (CRUD)

**Aktor:** Lekarz
**Kontekst:** Przychodzi nowy pacjent z historią alergii.
**Akcja:** Lekarz tworzy profil w Dashboardzie, dodając listę leków i alergii.
**Wynik systemu:** Dane zostają zapisane w bazie PostgreSQL i są automatycznie pobierane przy każdej kolejnej analizie.
**Wartość:** Bezpieczeństwo danych i ciągłość leczenia.

> **[СКРИНШОТ: Форма создания профиля пациента]**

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

> **[СКРИНШОТ: Логи сервера или Swagger UI, показывающие время ответа]**

---

## Cytaty z Badań (Uzasadnienie UX)

> "Najgorsze jest przekopywanie się przez stare wyniki, żeby sprawdzić, czy pacjent miał już podobne objawy."
> — **Dr Marek (Persona Lekarza)** -> *Rozwiązane przez: Centralna Baza Pacjentów*

> "Chcę po prostu wiedzieć, czy to zapalenie płuc, czy nie, bez czekania 3 dni na opis radiologa."
> — **Pacjent z SOR** -> *Rozwiązane przez: Szybka Analiza AI*

> "Potrzebuję narzędzia, które nie tylko daje wynik, ale wyjaśnia dlaczego."
> — **Student Medycyny** -> *Rozwiązane przez: Czat z Asystentem i Heatmapy*