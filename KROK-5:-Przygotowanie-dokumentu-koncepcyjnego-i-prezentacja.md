# KROK 5: Realizacja Backlogu i Plan Wykonania

**Faza:** Development & Implementation  
**Status:** W trakcie (Core MVP zrealizowane)

> [СКРИНШОТ: Diagram Gantta lub Timeline projektu]

---

## Cel

Zbudować i wdrożyć backlog **zgodnie z realnym zakresem MVP**, opartym na architekturze **client–server (FastAPI + Streamlit)**, z naciskiem na działający pipeline diagnostyczny end-to-end.

---

## 1. Struktura Backlogu

Backlog został podzielony na cztery kategorie techniczne, odpowiadające warstwom aplikacji:

- **A. Backend & Infrastructure**  
  Logika serwerowa, baza danych, bezpieczeństwo

- **B. AI Core**  
  Moduły ML: computer vision + LLM

- **C. Frontend (UI/UX)**  
  Interfejs użytkownika (Streamlit)

- **D. Future Development**  
  Funkcje wymagające integracji zewnętrznych lub certyfikacji

---

## 2. Backlog Główny — MVP (Zrealizowane)

### A. Backend & Infrastructure

**Konfiguracja Bazy Danych (PostgreSQL)**  
Opis: Uruchomienie bazy danych i wdrożenie schematu tabel z użyciem SQLAlchemy.

- `users` — konta lekarzy  
- `patients` — dane pacjentów (JSONB: choroby, leki)  
- `analysis_results` — powiązanie wyników diagnostycznych z pacjentem  

**System Autoryzacji (Auth)**  
Opis: Zabezpieczenie API tokenami JWT.

- Endpoint `POST /auth/token` — generowanie tokenów  
- Middleware — blokada dostępu dla niezalogowanych użytkowników  

---

### B. AI Core (Silnik Diagnostyczny)

**Moduł Analizy Obrazu (Computer Vision)**  
Opis: Model TorchXRayVision przetwarza obrazy RTG (PNG/JPG).

- **Wejście:** plik obrazu  
- **Wyjście:**  
  - prawdopodobieństwa 18 patologii  
  - mapa ciepła (Grad-CAM)  
- **Wydajność:** inferencja < 5 s na CPU  

**Generowanie Raportów (LLM)**  
Opis: Model językowy generuje opis diagnostyczny na podstawie wyników analizy obrazu.

- Sekcje raportu:  
  - „Wykryte zmiany”  
  - „Sugerowane działania”  
  - „Poziom pilności”  

---

### C. Frontend (UI/UX)

**Dashboard Lekarza**  
Opis: Główny panel aplikacji w Streamlit.

- Lista pacjentów (pobierana z API)  
- Formularz dodawania nowego pacjenta  

**Workspace Analityczny**  
Opis: Ekran wykonywania diagnozy.

- Upload plików (Drag & Drop)  
- Wizualizacja: obraz oryginalny vs heatmapa  
- Sekcja czatu kontekstowego z asystentem AI  

> [СКРИНШОТ: Zrzut kodu lub struktura commitów na GitHub]

---

## 3. Backlog „SHOULD HAVE” (W trakcie / Planowane)

- **Eksport do PDF**  
  Pobieranie sformatowanego raportu z brandingiem kliniki

- **Zaawansowane filtrowanie pacjentów**  
  Wyszukiwanie po PESEL lub nazwisku

- **Logi techniczne (Server-side)**  
  Zapisywanie błędów API do plików (bez danych wrażliwych)

---

## 4. Backlog „COULD HAVE” (Opcjonalne)

- **Tryb ciemny (Dark Mode)**  
  Pełne dostosowanie stylów CSS w Streamlit

- **Statystyki globalne**  
  Wykresy w panelu admina (np. najczęstsze choroby w danym miesiącu)

---

## 5. Backlog — Plany na Przyszłość (Poza MVP)

- **Obsługa DICOM**  
  Natywne renderowanie plików `.dcm` w przeglądarce

- **Integracja HL7 / FHIR**  
  Pobieranie danych z systemów HIS

- **Wersja mobilna (PWA)**  
  Interfejs zoptymalizowany pod tablety

- **Analiza wielomodalna**  
  Łączenie RTG z wynikami badań laboratoryjnych

- **Certyfikacja medyczna**  
  Dostosowanie do norm ISO dla wyrobów medycznych
