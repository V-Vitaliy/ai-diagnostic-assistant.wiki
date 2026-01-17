**Faza:** Product Planning & Execution  
**Status:** Zakończono (funkcje zaimplementowane w kodzie)

---

## Cel

Wybrać zestaw funkcjonalności umożliwiający **pełne przejście ścieżki diagnostycznej** (od logowania do wyniku) z użyciem dostępnych technologii: **Python, PyTorch, SQL**.  
Priorytetem jest **balans między złożonością modeli AI a wydajnością aplikacji webowej**.

---

## Kryteria Priorytetyzacji

- **MUST HAVE** – Funkcje krytyczne dla działania systemu  
  *(logowanie, baza danych, analiza RTG)*

- **SHOULD HAVE** – Istotne dla UX, ale nieblokujące diagnozy  
  *(np. eksport PDF, filtry)*

- **COULD HAVE** – Funkcje dodatkowe, jeśli pozwoli czas  
  *(np. DICOM, dark mode)*

- **WON’T HAVE YET** – Zbyt kosztowne lub wymagające certyfikacji medycznej

---

## Priorytetyzacja Funkcji (MSCW)

### MUST HAVE — MVP (zrealizowane w kodzie)

- **System Uwierzytelniania (Auth)**  
  Logowanie lekarza, JWT, ochrona danych pacjenta

- **Centralna Baza Pacjentów (PostgreSQL)**  
  CRUD profili pacjentów, historia chorób i leków

- **Silnik Analizy Obrazu (AI Core)**  
  TorchXRayVision, detekcja patologii, heatmapy

- **Interfejs Diagnostyczny (UI)**  
  Streamlit dashboard do uploadu plików i wizualizacji wyników

- **Czat Kontekstowy**  
  Asystent AI odpowiadający na podstawie analizy i danych pacjenta

<img width=100% height=50% alt="Tablica Kanban z backlogiem zadań na GitHub Projects" src="https://github.com/user-attachments/assets/7fc62129-4d1e-4849-987a-cbe4a91b08e0" />

---

### SHOULD HAVE — Druga kolejność (w planach)

- **Eksport Raportów** – PDF z podsumowaniem badania  
- **Obsługa DICOM** – bezpośrednie czytanie `.dcm`  
- **Panel Administracyjny** – zarządzanie kontami lekarzy  
- **Statystyki Użycia** – liczba analiz / miesiąc

---

### COULD HAVE — Opcjonalne

- **Wersja Mobilna** – interfejs na tablety  
- **Integracja z E-Receptą** – sugestie kodów recept  
- **Voice-to-Text** – dyktowanie objawów

---

### WON’T HAVE YET — Odłożone

- **Integracja HL7 / FHIR** – zbyt duża złożoność na semestr  
- **Moduł Płatności** – projekt jako narzędzie wewnętrzne, nie SaaS

---

## Wybrany Zakres MVP (Ostateczny)

Wersja wdrożeniowa **v1.0** obejmuje zamknięty obieg danych:

- **Bezpieczeństwo:** FastAPI Security (OAuth2 + Bearer Token)  
- **Dane:** PostgreSQL + AsyncPG  
- **Inteligencja:** Computer Vision + LLM (chat, raporty)  
- **Interfejs:** Streamlit (SPA)

<img width=100% height=50% alt="Struktura plików w głównym repozytorium GitHub" src="https://github.com/user-attachments/assets/1ad03cc0-d388-4b78-8467-27fbf70bb979" />

---

## Związek z Hipotezami Wartości

| Hipoteza Biznesowa | Rozwiązanie w Kodzie | Wynik (Value) |
|-------------------|---------------------|---------------|
| Skrócenie czasu diagnozy | `image_analysis.py` (auto-detekcja) | Wynik < 5 sekund |
| Redukcja błędów ludzkich | `chat.py` (kontekst kliniczny) | Ostrzeżenia o korelacjach |
| Centralizacja wiedzy | `patients.py` (PostgreSQL) | Brak papierowych notatek |
| Zrozumiałość dla pacjenta | `report_generation.py` (LLM) | Język niemedyczny |
| Bezpieczeństwo danych | `auth.py` (JWT middleware) | Zgodność z RODO |

