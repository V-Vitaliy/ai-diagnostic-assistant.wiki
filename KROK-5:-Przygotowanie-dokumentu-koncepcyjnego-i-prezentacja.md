## Cel
Zbudować backlog w zgodzie z realnym zakresem MVP 

---

## 1. Struktura backlogu
Backlog podzielony na cztery kategorie:

A. **Core AI** — funkcje niezbędne do interpretacji badań i generowania treści
B. **Aplikacja kliencka (UI/UX)**
C. **Elementy niskiego ryzyka** — to, co da się zrobić bez pełnej infrastruktury backendowej
D. **Plany na przyszłość** — wszystko, co wymaga prywatności, szyfrowania, lokalnego modelu, braku chmury

---

## 2. Backlog główny (MVP)

### A. MVP
1. **Moduł interpretacji badań**  
Opis: model przetwarza tekst opisu badania i zwraca uproszczoną interpretację.  
– wejście: tekst opisu badania  
– wyjście: interpretacja + klarowne wyjaśnienie  
– spójny format odpowiedzi  
– test działania w UI  

2. **Strukturalna odpowiedź**  
Sekcje wyjściowe:  
– „Co to znaczy”  
– „Co zrobić dalej”  
– „Czy jest to pilne”  


3. **Podstawowa personalizacja kontekstowa**  
Opis: model uwzględnia ostatnie interakcje zapisane po stronie przeglądarki (bez danych medycznych).  
DoD: dostęp do 1–3 poprzednich zapytań w localStorage.

---

### B. UI/UX
4.
Zawartość:  
– pole do wklejenia/wpisania wyniku  
– przycisk „Analizuj”  
– sekcja odpowiedz

5. **Lokalna książka pacjenta**  
– lista ostatnich analiz  
– brak eksportu  
– zapis na serwerze  

---

### C. Elementy niskiego ryzyka 
6. **Warstwa UI**  

7. **Testy jednostkowe dla modułu interpretacji**  

8. **Dokumentacja instalacyjna do pracy lokalnej**  
Proste instrukcje uruchomienia UI.  
- README + folder /docs.

---

## 3. Backlog „SHOULD HAVE”
9. **Podstawowy triage PILNE / NIEPILNE**  
Reguły deterministyczne + potwierdzenie przez model.

10. **Onboarding bez rejestracji**  
Krótka sekcja „Jak korzystać”

11. **Lokalne logi techniczne**  
Wyłącznie błędy UI, bez treści medycznych.

---

## 4. Backlog „COULD HAVE”
12. Eksport PDF generowany po stronie użytkownika  
13. Prosty panel statystyk działania UI (offline)

---

## 5. Backlog „PLANY NA PRZYSZŁOŚĆ”  

– tryb pełnej prywatności (zero połączeń sieciowych)  
– rozszerzone szyfrowanie lokalnych danych  
– integracja z modelem działającym lokalnie  
– logowanie i SSO  
– dashboard ROI  
– panel administratora  
– integracje z HIS  
– archiwizacja danych na backendzie  
– pełna architektura on-premise  

