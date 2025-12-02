

## 1. Struktura backlogu

Backlog podzielony na cztery kategorie:

**A. Core AI** — funkcje kluczowe dla przepływu diagnostycznego.
**B. Aplikacja kliencka (UI/UX)** — to, co użytkownik faktycznie widzi.
**C. Bezpieczeństwo i lokalność** — zgodność z założeniami: brak chmury, prywatność, szyfrowanie.
**D. Techniczne fundamenty** — stabilność, testy, konfiguracja.

---

## 2. Backlog główny

### A. Core AI (MVP)

#### 1. Moduł interpretacji badań

**Opis:** Model przyjmuje treść opisu badania, generuje klarowną interpretację.
**Definition of Done:**
– wejście: tekst opisu badania
– wyjście: interpretacja + uproszczone wyjaśnienie
– brak zapisu danych
– test lokalny

#### 2. Strukturalna odpowiedź (3 sekcje)

**Sekcje:**
– „Co to znaczy”
– „Co mam zrobić dalej”
– „Czy jest to pilne”
**DoD:** format JSON → UI renderuje sekcje zawsze w tej samej kolejności.

#### 3. Podstawowa personalizacja kontekstowa

**Opis:** AI uwzględnia poprzednie zapytanie z lokalnej pamięci (bez danych medycznych użytkownika).
**DoD:** dostęp do ostatnich 1–3 interakcji zapisanych lokalnie.

---

### B. Aplikacja kliencka (UI/UX)

#### 4. Minimalny UI (jedna strona)

**Zawartość:**
– pole wklejenia lub wpisania wyniku
– przycisk „Analizuj”
– render sekcji odpowiedzi
– sekcja „ostatnie interakcje” (lokalnie)
**DoD:** działa w przeglądarce, bez logowania.

#### 5. Lokalna książka pacjenta

**Opis:** zapis historii zapytań w przeglądarce (localStorage).
**DoD:**
– lista ostatnich 5 analiz
– bez możliwości eksportu
– zero danych wysyłanych na serwer

---

### C. Bezpieczeństwo i lokalność

#### 6. Tryb prywatny (zero backendu)

**Opis:** cały runtime po stronie klienta + lokalny LLM lub API lokalne.
**DoD:**
– żadna treść nie wychodzi poza urządzenie
– twardy blok gdy UI próbuje wykonać request do sieci

#### 7. Szyfrowanie lokalnych danych

**Opis:** klucze generowane per sesja, szyfrowanie w localStorage.
**DoD:** lokalna książka pacjenta zaszyfrowana AES.

---

### D. Techniczne fundamenty

#### 8. Integracja z lokalnym modelem

**Opis:** obsługa lokalnego LLM
**DoD:**
– komenda `run ...`
– UI wykrywa, czy model działa lokalnie
– fallback komunikat „uruchom model”

#### 9. Testy jednostkowe dla modułu interpretacji

**DoD:** 10 minimalnych testów przykładowych przypadków.

#### 10. Dokumentacja instalacji lokalnej

**Opis:**
– jak uruchomić UI
– jak uruchomić lokalny model
– jak wyłączyć jakiekolwiek logowanie
**DoD:** README + folder `/docs`.

---

## 3. Backlog „SHOULD HAVE” (druga kolejność)

#### 11. Triage PILNE / NIEPILNE (dla lekarza POZ)

– prosta reguła na podstawie słów kluczowych
– nie AI, tylko deterministyczny filtr + potwierdzenie przez model

#### 12. Onboarding bez rejestracji

– krótka sekcja „Jak korzystać”
– instrukcja o prywatności

#### 13. Proste logi techniczne lokalne

– ograniczone do błędów UI
– brak treści medycznych

---

## 4. Backlog „COULD HAVE”

#### 14. Eksport PDF (lokalny, bez serwera)

#### 15. Prosty dashboard offline (statystyki lokalne)

---

## 5. Backlog „WON’T HAVE w MVP yet”

– integracje HIS
– dashboard ROI
– panel zarządcy
– archiwizacja danych na backendzie
