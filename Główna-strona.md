
# Projekt: AI Diagnostic Assistant

Kurs: Projekt interdyscyplinarny (semestr V)

Status: W trakcie realizacji

## Szybkie Linki

| Zasób               | Link                                                                                                                                                                               |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Repozytorium GitHub | [https://github.com/V-Vitaliy/ai-diagnostic-assistant](https://github.com/V-Vitaliy/ai-diagnostic-assistant)                                                                       |
| Persony (Figma)     | [https://www.figma.com/design/4nh6Xon7uW1uDnPGoE43uG/Persons?node-id=1-4645](https://www.figma.com/design/4nh6Xon7uW1uDnPGoE43uG/Persons?node-id=1-4645)                           |
| Backlog Produktu    | [https://github.com/users/V-Vitaliy/projects/4](https://github.com/users/V-Vitaliy/projects/4)                                                                                     |
| Mockup interfejsu   | [https://www.figma.com/design/KSyA3eRr87HLkSUxQtqesK/AI-diagnostic-assistant?node-id=0-1](https://www.figma.com/design/KSyA3eRr87HLkSUxQtqesK/AI-diagnostic-assistant?node-id=0-1) |

## Skład Zespołu

| Rola                                      | Osoba     |
| ----------------------------------------- | --------- |
| Product Owner, Team Lead, AI/Backend Lead | Vitaliy   |
| Backend Developer                         | Vladyslav |
| QA & Documentation Specialist / PM        | Dzhastin  |
| Frontend Developer (Lead)                 | Matsvei   |

---

# Podział Ról i Obowiązków Zespołu

## 1. Product Owner, Team Lead & AI/Backend Lead (Vitaliy)

**Rola:** architekt, wizjoner, główny specjalista techniczny.
**Zakres:** strategia produktu, struktura techniczna, kluczowe moduły AI.

### Obowiązki

* Zarządzanie backlogiem produktu i pisanie user stories.
* Organizacja pracy zespołu, zarządzanie repozytorium, kontrola terminów.
* Projektowanie architektury backendu.
* Integracja modeli AI i kontrola jakości kodu.

## 2. Backend Developer (Vladyslav)

**Rola:** główny wykonawca backendu.

### Obowiązki

* Tworzenie endpointów API w FastAPI.
* Obsługa przetwarzania danych wejściowych.
* Integracja z bazą danych PostgreSQL.
* Wsparcie przy zadaniach backendowych.

## 3. Frontend Developer (Matsvei)

**Rola:** projektant i twórca interfejsu użytkownika.

### Obowiązki

* Budowa UI w Streamlit.
* Implementacja logiki stron i komponentów.
* Kontrola jakości kodu frontendowego.

## 4. QA & Documentation Specialist / PM (Dzhastin)

**Rola:** jakość, dokumentacja, zgodność z wymaganiami.

### Obowiązki

* Tworzenie dokumentacji projektowej.
* Testy manualne i raportowanie błędów.
* Opracowanie materiałów do prezentacji końcowej.

---

# Architektura

## 1. Architektura ogólna

System działa w trzech kontenerach Docker:

* **Frontend (Streamlit)** – UI
* **Backend (FastAPI)** – logika serwerowa i moduły AI
* **Database (PostgreSQL)** – dane pacjentów i analiz

## 2. Frontend (Streamlit)

**Plik główny:** `frontend/app.py`

### Moduły UI

* Boczny panel nawigacji
* Profil pacjenta
* Analiza danych
* Historia analiz
* Strony logowania i rejestracji

## 3. Backend (FastAPI)

### Struktura katalogów

```
backend/
└── app/
    ├── main.py
    ├── api/
    │   ├── endpoints/
    │   │   ├── patients.py
    │   │   └── analysis.py
    │   └── deps.py
    ├── core/
    │   ├── config.py
    │   └── security.py
    ├── db/
    │   ├── base.py
    │   ├── session.py
    │   └── models/
    │       ├── patient.py
    │       └── analysis_result.py
    ├── schemas/
    │   ├── patient.py
    │   └── analysis_result.py
    └── services/
        ├── image_analysis.py
        ├── report_generation.py
        └── patient_service.py
```

### Główne endpointy

#### patients.py

* `POST /patients/` – tworzenie pacjenta
* `GET /patients/` – lista pacjentów
* `GET /patients/{id}/` – dane pacjenta
* `PUT /patients/{id}/` – aktualizacja
* `GET /patients/{id}/analyses/` – historia analiz

#### analysis.py

* `POST /analyze/` – analiza obrazu i objawów:

  * pobranie pacjenta
  * analiza obrazu
  * integracja historii medycznej
  * wygenerowanie raportu LLM
  * zapis wyników

## 4. Przepływ danych

1. Frontend wysyła żądanie do backendu.
2. Backend pobiera dane pacjenta.
3. Backend wywołuje moduły AI.
4. LLM tworzy raport.
5. Wynik trafia do bazy danych.
6. Backend zwraca wynik.
7. Frontend prezentuje wynik.

---

# Projekt Bazy Danych

**Silnik:** PostgreSQL
**Założenie:** obrazy przechowywane w systemie plików, w bazie tylko ścieżki.

## Schemat relacji

`patients (1) --- (N) analysis_results`

Dodatkowo:
`sessions_chat` powiązane z analizami lub pacjentem.

## Tabela: patients

| Kolumna          | Typ          | Opis                      |
| ---------------- | ------------ | ------------------------- |
| id               | INTEGER PK   | identyfikator             |
| name             | VARCHAR(255) | imię i nazwisko           |
| birth_date       | DATE         | data urodzenia            |
| chronic_diseases | JSONB        | lista chorób przewlekłych |
| allergies        | JSONB        | alergie                   |
| medications      | JSONB        | lista leków               |
| created_at       | TIMESTAMPZ   | data utworzenia           |

## Tabela: analysis_results

| Kolumna            | Typ          | Opis                   |
| ------------------ | ------------ | ---------------------- |
| id                 | INTEGER PK   | identyfikator analizy  |
| patient_id         | INTEGER FK   | powiązanie z pacjentem |
| analysis_type      | VARCHAR(100) | typ analizy            |
| image_storage_path | TEXT         | ścieżka obrazu         |
| symptoms_input     | TEXT         | objawy                 |
| raw_model_outputs  | JSONB        | wynik surowy AI        |
| llm_report         | TEXT         | raport końcowy         |
| heatmap_base64     | TEXT         | mapa cieplna base64    |

## Tabela: chat_sessions

| Kolumna      | Typ               | Opis                 |
| ------------ | ----------------- | -------------------- |
| session_id   | UUID              | identyfikator sesji  |
| patient_id   | INTEGER FK        | kontekst zdrowotny   |
| analysis_id  | INTEGER FK / NULL | kontekst analizy     |
| history_json | JSONB             | pełna historia czatu |
| state_json   | JSONB             | pamięć agenta        |
| updated_at   | TIMESTAMPZ        | ostatnia aktywność   |

---