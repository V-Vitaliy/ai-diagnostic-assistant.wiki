# KROK 6: Konfiguracja Repozytorium i Standardy Pracy

**Status:** Zakończono  

> [СКРИНШОТ: Widok głównej strony repozytorium na GitHub]

## 1. Struktura Repozytorium

Projekt podzielony jest na dwa niezależne monorepo (**Backend** i **Frontend**) w ramach jednego repozytorium głównego.


ai-diagnostic-assistant/
├── .github/                # Konfiguracja workflow (opcjonalnie)
├── Backend/                # API i logika AI
│   ├── app/                # Kod źródłowy aplikacji
│   ├── venv/               # Środowisko wirtualne (ignorowane)
│   ├── requirements.txt    # Zależności Python (FastAPI, Torch)
│   └── Dockerfile          # Konteneryzacja backendu
├── Frontend/               # Interfejs użytkownika
│   ├── app.py              # Główny plik Streamlit
│   ├── pages/              # Podstrony (Dashboard, Chat)
│   ├── static/             # Pliki CSS i zasoby
│   └── requirements.txt    # Zależności frontendu
├── .gitignore              # Ignorowanie plików systemowych i venv
└── README.md               # Dokumentacja wstępna


## 2. Strategia Pracy z Kodem (Git Flow)

**Główna gałąź:**  
- `main` — kod produkcyjny, zawsze w stanie działającym

### Nazewnictwo gałęzi (Branch Naming)

- `feature/nazwa-funkcji` — nowe funkcjonalności  
  *(np. `feature/jwt-auth`)*  
- `fix/nazwa-bledu` — poprawki błędów  
  *(np. `fix/cors-origins`)*  
- `docs/nazwa-sekcji` — dokumentacja  
  *(np. `docs/wiki-setup`)*  

### Konwencja Commitów (Conventional Commits)

- `feat:` — nowa funkcjonalność  
- `fix:` — poprawka błędu  
- `docs:` — zmiany w dokumentacji  
- `refactor:` — zmiany techniczne bez wpływu na funkcjonalność  


# KROK 7: Plan Realizacji i Backlog (GitHub Projects)

**Narzędzie:** GitHub Projects (Kanban Board)

> [СКРИНШОТ: Tablica Kanban – Todo / In Progress / Done]

---

## 1. User Stories (Przykłady)

| ID    | Tytuł        | Jako (Aktor) | Chcę (Funkcja)                                   | Aby (Wartość)                         | Priorytet |
|------|--------------|--------------|--------------------------------------------------|--------------------------------------|-----------|
| US-01 | Logowanie    | Lekarz       | zalogować się bezpiecznie do systemu              | chronić dane pacjentów               | MUST      |
| US-02 | Analiza RTG  | Lekarz       | wgrać zdjęcie RTG i otrzymać wynik                | skrócić czas diagnozy                | MUST      |
| US-03 | Historia     | Lekarz       | widzieć historię analiz pacjenta                  | śledzić postępy leczenia             | MUST      |
| US-04 | Czat AI      | Lekarz       | zapytać o interpretację wyniku                    | uzyskać kontekstowe wyjaśnienie      | SHOULD    |

---

## 2. Harmonogram Sprintów

### Sprint 1: Setup & Backend Core (Tydzień 1–2)
- Inicjalizacja repozytorium i struktury plików  
- Konfiguracja PostgreSQL i modeli SQLAlchemy (`patient.py`, `user.py`)  
- Implementacja autoryzacji JWT (`auth.py`)  

### Sprint 2: AI Integration (Tydzień 3–4)
- Integracja modelu TorchXRayVision  
- Endpoint `/analyze/`  
- Generowanie map ciepła (Heatmaps / Grad-CAM)  

### Sprint 3: Frontend & Integration (Tydzień 5–6)
- Interfejs Streamlit (`dashboard.py`, `chat_workspace.py`)  
- Połączenie frontend ↔ backend  
- Testy manualne, poprawki CORS i timeoutów  

---

# KROK 8: Implementacja Rozwiązania

**Status:** Zakończono (Kod gotowy)

---

## Kluczowe Elementy Techniczne

### 1. Backend (FastAPI)
- W pełni asynchroniczne API  
- Problem: ciężkie obliczenia ML (Torch)  
- Rozwiązanie:  
  - `async def` dla I/O  
  - inferencja ML w warstwie serwisowej  

### 2. Baza Danych (PostgreSQL)
- Wykorzystanie typu **JSONB** dla:  
  - `chronic_diseases`  
  - `allergies`  
  - `medications`  
- Uzasadnienie: elastyczność bez migracji schematu  

### 3. Frontend (Streamlit)
- Zarządzanie stanem: `st.session_state`  
- Przechowywanie tokenu JWT  
- Stylizacja: Custom CSS przez `st.markdown` (dark mode)  

---

# KROK 9: Weryfikacja i Testy

**Metodologia:** Testy manualne i scenariuszowe

> [СКРИНШОТ: Swagger UI – poprawna odpowiedź API]

---

## Raport z Testów

| Scenariusz Testowy                  | Oczekiwany Rezultat                               | Wynik Rzeczywisty                         | Status |
|------------------------------------|---------------------------------------------------|-------------------------------------------|--------|
| Logowanie (błędne dane)             | 401 Unauthorized                                  | Komunikat błędu                           | ✅ PASS |
| Upload pliku `.txt`                 | 400 Bad Request                                   | Błąd walidacji                            | ✅ PASS |
| Analiza RTG (Pneumonia)             | >80% prawdopodobieństwa                           | Pneumonia 87%                             | ✅ PASS |
| Dostęp do cudzych danych            | Brak dostępu                                      | Lista pusta (filter `user_id`)           | ✅ PASS |

### Feedback i Poprawki
- Problem: CORS frontend ↔ backend  
- Naprawa: `CORSMiddleware` w `main.py` + konfiguracja w `config.py`  

---

# KROK 10: Finalna Dokumentacja i Prezentacja

**Status:** Gotowe do obrony  

> [СКРИНШОТ: Slajd tytułowy prezentacji]

---

## Struktura Prezentacji

### 1. Problem (Why)
- Lekarze przeciążeni danymi  
- Długi czas diagnozy  
- Niska zrozumiałość wyników dla pacjentów  

### 2. Rozwiązanie (What)
- **AI Diagnostic Assistant**  
- Jedno narzędzie: analiza obrazu + kartoteka + AI  
- Architektura: FastAPI + Streamlit  

### 3. Demo (How)
- Logowanie lekarza  
- Wybór pacjenta (Jan Kowalski)  
- Upload RTG  
- Analiza: heatmapa + wynik procentowy  
- Czat: „Czy to wymaga hospitalizacji?”  

### 4. Wnioski i Plany
- **Osiągnięcia:** działający prototyp AI  
- **Lekcje:** problemy ML na Windows → Docker  
- **Next Steps:** DICOM + integracja HL7/FHIR  
