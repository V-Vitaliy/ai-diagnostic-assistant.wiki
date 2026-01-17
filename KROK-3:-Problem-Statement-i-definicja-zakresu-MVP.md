**Faza:** Product Definition
**Status:** Zakończono (Wdrożono w MVP)

## Problem Statement (Zaktualizowany)

Lekarze tracą do 40% czasu wizyty na manualną analizę obrazów diagnostycznych, wprowadzanie danych do wielu niepołączonych systemów oraz tłumaczenie pacjentom skomplikowanej terminologii medycznej.
Brakuje jednego, zintegrowanego narzędzia, które łączyłoby **wizualną analizę AI**, **automatyczne raportowanie** oraz **centralną bazę pacjentów**, pozwalając na szybki triage i generowanie zrozumiałych wyjaśnień w czasie rzeczywistym.

---

## Cele Produktowe

1. **Automatyzacja Diagnozy Wstępnej** — wykorzystanie Computer Vision (TorchXRayVision) do natychmiastowego wykrywania patologii na zdjęciach RTG.
2. **Centralizacja Danych** — zastąpienie rozproszonych notatek jedną cyfrową kartoteką pacjenta (PostgreSQL).
3. **Wsparcie Edukacyjne (Explainable AI)** — dostarczenie wizualnych map ciepła (Heatmaps) oraz tekstowych wyjaśnień (LLM), które lekarz może pokazać pacjentowi.
4. **Bezpieczeństwo i Kontekst** — dostęp do danych tylko dla autoryzowanych użytkowników, z zachowaniem historii leczenia przy każdej analizie.

---

## Zakres MVP (Zrealizowany w Kodzie)

Poniższe funkcjonalności zostały zaimplementowane w wersji 1.0.

### 1. Moduł Uwierzytelniania i Zarządzania Sesją

* **Funkcjonalność:** Logowanie lekarza, obsługa tokenów JWT, ochrona endpointów API.
* **Cel:** Zapewnienie, że dane medyczne są dostępne tylko dla uprawnionego personelu.
* **Status w kodzie:** `auth.py`, `login_page.py`.

<img width=100% height=50% alt="Ekran logowania do systemu MediChat AI" src="https://github.com/user-attachments/assets/faeb1f30-29f0-4a94-9b6b-67ab426157c5" />


### 2. Cyfrowa Kartoteka Pacjenta (CRUD)

* **Funkcjonalność:** Tworzenie profili pacjentów, zapisywanie chorób przewlekłych, alergii i przyjmowanych leków.
* **Technologia:** PostgreSQL + JSONB (elastyczna struktura danych).
* **Status w kodzie:** `patients.py`, tabela `patients`.

<img width=100% height=50% alt="Panel zarządzania pacjentami z opcją dodawania profilu" src="https://github.com/user-attachments/assets/0e4bdffb-62dd-4215-8323-f8f014aa1517" />


### 3. Zaawansowana Analiza Obrazowa

* **Funkcjonalność:** Przesyłanie plików RTG, detekcja 18 typów patologii (m.in. Pneumonia, Effusion), generowanie map prawdopodobieństwa.
* **Technologia:** PyTorch, TorchXRayVision, Grad-CAM.
* **Status w kodzie:** `image_analysis.py`, endpoint `/analyze/`.

![Szczegółowa wizualizacja segmentacji tomografii komputerowej](https://github.com/user-attachments/assets/c82e7628-3763-4771-8fc6-005f3a1c2b46)


### 4. Inteligentny Asystent i Raportowanie

* **Funkcjonalność:** Automatyczne generowanie opisu badania przez LLM oraz czat kontekstowy pozwalający na zadawanie pytań do wyniku (np. "Jakie leki podać przy tych objawach?").
* **Status w kodzie:** `report_generation.py`, `chat.py`.

---

## Cele na Przyszłość (Roadmap)

Funkcje przewidziane do rozwoju po weryfikacji MVP:

1. **Integracja HL7/FHIR:** Połączenie z systemami szpitalnymi w celu automatycznego pobierania skierowań.
2. **Obsługa formatu DICOM:** Bezpośrednie przetwarzanie surowych plików medycznych (obecnie konwersja do obrazów rastrowych).
3. **Wersja Mobilna:** Aplikacja dla lekarzy wykonujących obchody.
4. **Moduł Analizy CT/MRI:** Rozszerzenie modeli AI o obrazy trójwymiarowe.
5. **Audytowalność:** Pełne logi dostępowe (kto i kiedy oglądał dane pacjenta) zgodne z RODO/HIPAA.

<img width=100% height=50% alt="unnamed" src="https://github.com/user-attachments/assets/ee470d78-4bf2-4b0e-af02-5a6d0adcb5a0" />


---

## Uzasadnienie Wyboru Zakresu MVP

Wybrany zestaw funkcji (Auth + Patient DB + X-Ray AI + Chat) stanowi **minimalny zestaw konieczny** do przeprowadzenia pełnego procesu diagnostycznego w jednym narzędziu.
Odejście od wersji "statycznej" (bez bazy danych) na rzecz pełnego backendu było konieczne, aby umożliwić **personalizację diagnozy** (uwzględnienie historii chorób przy analizie AI), co stanowi główną wartość dodaną produktu.

---

## Kryteria Sukcesu MVP

1. **Wydajność Systemu:** Czas przetwarzania obrazu i wygenerowania raportu poniżej 10 sekund.
2. **Poprawność Techniczna:** Backend poprawnie obsługuje współbieżne zapytania (Async I/O).
3. **Użyteczność:** Lekarz jest w stanie przejść ścieżkę "Logowanie -> Wybór Pacjenta -> Analiza -> Wynik" bez błędów krytycznych.
4. **Integracja Danych:** System poprawnie łączy wynik z obrazu z danymi tekstowymi z bazy pacjentów w jednym raporcie.

---

## Hipotezy do Walidacji

1. **H1:** Lekarze preferują gotowy draft opisu badania (wygenerowany przez AI) nad pisaniem go od zera (oszczędność czasu > 30%).
2. **H2:** Wizualizacja obszaru chorobowego (Heatmap) zwiększa zaufanie lekarza do algorytmu w porównaniu do samego wyniku procentowego.
3. **H3:** Możliwość "rozmowy" z historią choroby pacjenta zmniejsza ryzyko przeoczenia interakcji lekowych.

---

## Decyzje Projektowe (Architectural Decisions)

* **FastAPI vs Django:** Wybrano FastAPI ze względu na wydajność asynchroniczną, kluczową przy obsłudze modeli ML.
* **Streamlit vs React:** Wybrano Streamlit dla szybkiego prototypowania interfejsu w Pythonie, co pozwoliło zespołowi Backend-heavy dostarczyć działający UI w krótszym czasie.
* **PostgreSQL (JSONB):** Zastosowano hybrydowy model danych, aby łatwo dodawać nowe pola medyczne (np. nowe typy alergii) bez konieczności migracji schematu całej bazy.