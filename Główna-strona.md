# Projekt: AI Diagnostic Assistant

**Kurs:** Projekt interdyscyplinarny (semestr V)
**Status:** W trakcie realizacji (Etap Wdrożenia i Dokumentacji)

<img width=100% height=50% alt=" (Login window)" src="https://github.com/user-attachments/assets/361a6839-f2f8-4bd4-a581-27bd01db4536" />

## Szybkie Linki

| Zasób | Link |
| --- | --- |
| **Repozytorium GitHub** | [https://github.com/V-Vitaliy/ai-diagnostic-assistant](https://github.com/V-Vitaliy/ai-diagnostic-assistant) |
| **Persony (Figma)** | [https://www.figma.com/design/4nh6Xon7uW1uDnPGoE43uG/Persons?node-id=1-4645](https://www.figma.com/design/4nh6Xon7uW1uDnPGoE43uG/Persons?node-id=1-4645) |
| **Backlog Produktu** | [https://github.com/users/V-Vitaliy/projects/4](https://github.com/users/V-Vitaliy/projects/4) |
| **Mockup interfejsu** | [https://www.figma.com/design/KSyA3eRr87HLkSUxQtqesK/AI-diagnostic-assistant?node-id=0-1](https://www.figma.com/design/KSyA3eRr87HLkSUxQtqesK/AI-diagnostic-assistant?node-id=0-1) |

## Skład Zespołu

| Rola | Osoba |
| --- | --- |
| **Team Lead, AI/Backend Lead** | Vitaliy |
| **Backend Developer** | Vladyslav |
| **Frontend Developer (Lead)** | Matsvei |
| **QA & Documentation Specialist / PM** | Dzhastin |

---

# Podział Ról i Obowiązków Zespołu

## 1. Team Lead & AI/Backend Lead (Vitaliy)

**Rola:** Architekt systemu, wizjoner produktu i główny specjalista techniczny.
**Zakres:** Strategia rozwoju, architektura mikroserwisów, implementacja rdzenia AI.

### Obowiązki

* Definiowanie wizji produktu, zarządzanie backlogiem i priorytetyzacja zadań.
* Nadzór nad jakością kodu (Code Review) oraz zarządzanie repozytorium GitHub.
* Projektowanie i implementacja architektury backendowej.
* Integracja modeli uczenia maszynowego (TorchXRayVision) i algorytmów generatywnych.

## 2. Backend Developer (Vladyslav)

**Rola:** Główny programista warstwy serwerowej.

### Obowiązki

* Implementacja REST API przy użyciu frameworka FastAPI.
* Opracowanie logiki przetwarzania danych wejściowych i walidacji schematów (Pydantic).
* Konfiguracja i optymalizacja zapytań do asynchronicznej bazy danych PostgreSQL.
* Implementacja mechanizmów bezpieczeństwa i autoryzacji (JWT).

## 3. Frontend Developer (Matsvei)

**Rola:** Projektant i programista interfejsu użytkownika.

### Obowiązki

* Tworzenie interaktywnego interfejsu w technologii Streamlit.
* Implementacja logiki klienta: zarządzanie stanem sesji, routing, obsługa formularzy.
* Integracja interfejsu z endpointami REST API backendu.
* Stylizacja aplikacji (CSS) i dbałość o User Experience (UX).

## 4. QA & Documentation Specialist / PM (Dzhastin)

**Rola:** Specjalista ds. jakości i dokumentacji, wsparcie w zarządzaniu projektem.

### Obowiązki

* Tworzenie i utrzymanie kompleksowej dokumentacji technicznej i projektowej.
* Przeprowadzanie testów manualnych i weryfikacja zgodności ze specyfikacją.
* Raportowanie błędów i nadzór nad ich poprawą.
* Przygotowanie materiałów prezentacyjnych na zakończenie projektu.

---

# Architektura Systemu

## 1. Architektura Ogólna

System został zaprojektowany w architekturze klient-serwer z wykorzystaniem konteneryzacji Docker, co zapewnia skalowalność i łatwość wdrożenia.

* **Frontend (Streamlit):** Warstwa prezentacji danych i interakcji z użytkownikiem.
* **Backend (FastAPI):** Warstwa logiki biznesowej, obsługi API i przetwarzania AI.
* **Database (PostgreSQL):** Warstwa trwałego przechowywania danych relacyjnych i dokumentowych (JSONB).

<img width=100% height=50% alt="Schemat architektury systemu z podziałem na kontenery Docker" src="https://github.com/user-attachments/assets/48b5616f-b0fe-43ff-9748-90978681a74f" />


## 2. Frontend (Streamlit)

**Główny plik wejściowy:** `Frontend/app.py`

Aplikacja kliencka implementuje architekturę Single Page Application (SPA) z zarządzaniem stanem sesji użytkownika.

### Główne Moduły i Funkcjonalności

* **Authentication Module (`login_page`):** Obsługa logowania i zarządzania tokenami sesji (JWT). Dostęp do głównych funkcji aplikacji jest zablokowany dla niezalogowanych użytkowników.
* **Dashboard (`dashboard`):** Panel główny lekarza, zawierający listę pacjentów i skróty do kluczowych akcji.
* **Analysis Workspace:** Interfejs do przesyłania obrazów medycznych (RTG), wprowadzania objawów i wyświetlania wyników analizy AI.
* **Chat Workspace (`chat_workspace`):** Interfejs konwersacyjny (chatbot) pozwalający na zadawanie pytań dotyczących diagnozy i historii pacjenta.
* **Session State Management:** Globalne zarządzanie stanem aplikacji (dane pacjenta, historia czatu, tokeny autoryzacyjne) w obiekcie `st.session_state`.
* **Routing System:** Dynamiczne przełączanie widoków w oparciu o stan sesji (`page` variable).

<img width=100% height=50% alt=" (Główny panel lekarza z listą pacjentów w interfejsie Streamlit)" src="https://github.com/user-attachments/assets/0385b345-be68-416e-9f58-3c2022c70bbc" />


## 3. Backend (FastAPI)

**Główny plik wejściowy:** `Backend/app/main.py`

Backend udostępnia asynchroniczne REST API.

### Struktura Katalogów

```text
backend/app/
├── main.py                 # Punkt wejścia aplikacji, konfiguracja CORS i Middleware
├── api/
│   ├── deps.py             # Zależności (weryfikacja tokenu, sesja DB)
│   └── endpoints/
│       ├── auth.py         # Logowanie i rejestracja
│       ├── patients.py     # Zarządzanie pacjentami (CRUD)
│       ├── analysis.py     # Logika analizy AI
│       └── chat.py         # Obsługa czatu z asystentem
├── core/
│   └── config.py           # Konfiguracja środowiska
├── db/
│   ├── session.py          # Konfiguracja połączenia z bazą danych
│   └── models/             # Modele ORM (SQLAlchemy)
│       ├── user.py         # Model użytkownika
│       ├── patient.py      # Model pacjenta
│       └── analysis.py     # Model wyniku analizy
└── services/
    ├── image_analysis.py   # Integracja z modelami wizyjnymi
    └── report_generation.py # Generowanie raportów tekstowych

```

### Kluczowe Endpointy API

#### Moduł Auth (`auth.py`)

* `POST /auth/login` – Uwierzytelnienie użytkownika i wydanie tokenu dostępu.

#### Moduł Patients (`patients.py`)

* `POST /patients/` – Utworzenie nowej karty pacjenta.
* `GET /patients/` – Pobranie listy pacjentów przypisanych do zalogowanego lekarza.
* `GET /patients/{id}` – Szczegółowe dane pacjenta.

#### Moduł Analysis (`analysis.py`)

* `POST /analyze/` – Uruchomienie procesu diagnostycznego:
1. Przetworzenie obrazu przez modele wizyjne.
2. Analiza objawów tekstowych.
3. Generacja raportu końcowego przez LLM.
4. Zapis wyniku w bazie danych.



#### Moduł Chat (`chat.py`)

* `POST /chat/` – Interakcja z asystentem AI w kontekście konkretnego pacjenta lub analizy.

> **[СКРИНШОТ]**

## 4. Przepływ Danych (Data Flow)

1. **Inicjacja:** Użytkownik (Lekarz) loguje się przez Frontend i wybiera pacjenta.
2. **Żądanie:** Frontend wysyła żądanie HTTP (z tokenem autoryzacyjnym) do Backendu (np. uruchomienie analizy).
3. **Przetwarzanie:** Backend weryfikuje uprawnienia, pobiera dane pacjenta z Bazy Danych i uruchamia odpowiednie serwisy AI.
4. **Wnioskowanie AI:** Modele generują wyniki (klasyfikacja obrazu + raport tekstowy).
5. **Persystencja:** Wyniki są zapisywane w Bazie Danych (PostgreSQL).
6. **Odpowiedź:** Backend zwraca sformatowany wynik (JSON) do Frontendu.
7. **Prezentacja:** Frontend wizualizuje dane (wykresy, tekst, mapa cieplna) dla użytkownika.

---

# Projekt Bazy Danych

**Silnik:** PostgreSQL (z obsługą typów JSONB)
**Podejście:** Hybrydowe (Relacyjne + Dokumentowe)

## Schemat Relacji

`Users (1) --- (N) Patients (1) --- (N) Analysis Results`
`Patients (1) --- (N) Chat Sessions`

## Szczegółowy Opis Tabel

### Tabela: users

Przechowuje dane autoryzacyjne personelu medycznego.

| Kolumna | Typ | Opis |
| --- | --- | --- |
| id | INTEGER PK | Unikalny identyfikator użytkownika |
| email | VARCHAR | Adres email (login) |
| hashed_password | VARCHAR | Skrót hasła |
| role | VARCHAR | Rola w systemie (np. lekarz) |

### Tabela: patients

Przechowuje dane demograficzne i medyczne pacjentów.

| Kolumna | Typ | Opis |
| --- | --- | --- |
| id | INTEGER PK | Unikalny identyfikator pacjenta |
| user_id | INTEGER FK | Klucz obcy do tabeli users (właściciel rekordu) |
| name | VARCHAR(255) | Imię i nazwisko |
| birth_date | DATE | Data urodzenia |
| chronic_diseases | JSONB | Lista chorób przewlekłych (format JSON) |
| allergies | JSONB | Lista alergii (format JSON) |
| medications | JSONB | Lista przyjmowanych leków (format JSON) |
| created_at | TIMESTAMPZ | Data utworzenia profilu |

### Tabela: analysis_results

Przechowuje wyniki diagnozy AI.

| Kolumna | Typ | Opis |
| --- | --- | --- |
| id | INTEGER PK | Unikalny identyfikator analizy |
| patient_id | INTEGER FK | Klucz obcy do tabeli patients |
| analysis_type | VARCHAR(100) | Typ badania (np. Chest X-Ray) |
| image_storage_path | TEXT | Ścieżka do pliku obrazu na serwerze |
| symptoms_input | TEXT | Opis objawów wprowadzony przez lekarza |
| raw_model_outputs | JSONB | Surowe wyniki prawdopodobieństwa z modelu AI |
| llm_report | TEXT | Interpretacja opisowa wygenerowana przez LLM |

### Tabela: chat_sessions

Przechowuje historię konwersacji z asystentem.

| Kolumna | Typ | Opis |
| --- | --- | --- |
| session_id | UUID PK | Unikalny identyfikator sesji czatu |
| patient_id | INTEGER FK | Kontekst pacjenta |
| analysis_id | INTEGER FK | Kontekst konkretnego badania (opcjonalnie) |
| history_json | JSONB | Pełna historia wiadomości (User/AI) |
| updated_at | TIMESTAMPZ | Czas ostatniej aktywności |