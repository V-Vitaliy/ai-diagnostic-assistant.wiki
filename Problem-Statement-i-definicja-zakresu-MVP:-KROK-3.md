
### Cel

Ustalić jednoznaczny problem projektowy oraz opisać minimalny zakres funkcjonalny, który ma realną wartość dla użytkownika i może zostać zweryfikowany w krótkim czasie.

**Efekt:** Precyzyjny Problem Statement + wybrany MVP gotowy do implementacji w KROK 4.

---

## Problem Statement

Użytkownicy potrzebują szybkiego, bezpiecznego i zrozumiałego narzędzia do uzyskania wstępnych informacji medycznych oraz interpretacji objawów, ponieważ obecny proces (wyszukiwarki, fora, rozproszona dokumentacja) jest zbyt wolny, niejednoznaczny i narażony na błędne wnioskowanie. Brak centralnej historii, brak jasnych wskazówek „co dalej” oraz obawy o prywatność powodują chaos, utratę czasu i przeciążenie personelu administracyjnego i klinicznego.
Niezbędne jest stworzenie lekkiego systemu, który dostarcza uporządkowanych odpowiedzi, szybkiego triage oraz minimalnej historii interakcji — bez budowania pełnej infrastruktury medycznej.

---

## Cele Produktowe (priorytetowane)

1. **Szybka interpretacja objawów:** Krótka, standaryzowana odpowiedź, która nie zastępuje lekarza, ale eliminuje niepewność użytkownika.
2. **Bezpieczna komunikacja:** Jeden prosty kanał wymiany informacji zamiast wielu niespójnych źródeł.
3. **Minimalna historia interakcji:** Przejrzysty zapis rozmowy lub zgłoszenia, który ogranicza powtarzanie danych.
4. **Triage:** Wskazanie stopnia pilności i możliwych kolejnych kroków.
5. **Zaufanie i przejrzystość:** Jasne ograniczenia narzędzia i informacja o ochronie danych.

---

## Zakres MVP (Minimum Viable Product)

### 1. Moduł konsultacji tekstowej (core)

* wbudowany czat przyjmujący opis objawów
* generowanie zwięzłej interpretacji
* proste zalecenia typu „obserwuj / zgłoś się do lekarza / pilna interwencja”
* jasne komunikaty o ograniczeniach i braku funkcji diagnostycznej

### 2. Podstawowy triage

* klasyfikacja poziomu pilności: **NIEPILNE / PILNE / BARDZO PILNE**
* krótkie uzasadnienie oparte na przesłanych objawach

### 3. Minimalna historia interakcji

* podgląd ostatnich konsultacji
* przejrzysty zapis konwersacji umożliwiający powrót do wcześniejszych informacji
* brak wymogu tworzenia pełnej dokumentacji medycznej

### 4. Warstwa zaufania

* prosty komunikat o RODO i sposobie przetwarzania danych
* podstawowe bezpieczeństwo (TLS, brak trwałej bazy danych)
* brak tworzenia kont — użycie tymczasowych sesji

---

## Elementy umyślnie **wyout-of-scope** dla MVP

* integracje z systemami szpitalnymi
* zaawansowane modele rekomendacji terapeutycznych
* przechowywanie pełnej historii medycznej
* wideokonsultacje
* moduły do fakturowania, rejestracji wizyt lub płatności
* panel administracyjny
* automatyczne generowanie raportów klinicznych

---

## Uzasadnienie wyboru MVP

* odpowiada na najpowszechniejsze pain pointy: brak jasności, brak szybkiej informacji, fragmentacja źródeł
* nie wymaga złożonych integracji ani infrastruktury medycznej
* pozwala zebrać dane o realnych przypadkach użycia i dopiero na ich podstawie rozwijać system
* minimalizuje ryzyko prawne przez jasne ograniczenia funkcji
* umożliwia szybki pilotaż w środowisku studenckim lub edukacyjnym

---

## Kryteria Sukcesu MVP

1. Użytkownik w ≤5 minut otrzymuje wstępną interpretację objawów.
2. ≥70% użytkowników uznaje odpowiedź za „jasną i zrozumiałą”.
3. W rozmowach nie pojawia się błędne wrażenie pełnej diagnostyki.
4. Liczba powtórnych pytań spowodowanych niezrozumieniem spada o ≥30% względem bazowego testu.
5. Triage jest spójny i przewidywalny w ≥90% testowanych przypadków.

---

## Hipotezy do walidacji w MVP

1. Użytkownik akceptuje brak pełnej dokumentacji medycznej, jeśli czat zapewnia szybkie i jasne informacje.
2. Triage zmniejsza liczbę pytań „co mam zrobić dalej?” o co najmniej połowę.
3. Przejrzystość zasad przetwarzania danych zwiększa deklarowane zaufanie o ≥20%.

---

## Decyzje projektowe

* **Jedno okno wejścia:** uproszczony interfejs czatu zamiast wielu modułów.
* **Jedna struktura odpowiedzi:** powtarzalny układ: objawy → interpretacja → triage → ograniczenia → kolejne kroki.
* **Minimalny stan po stronie serwera:** unikanie przechowywania danych zdrowotnych za wszelką cenę.
* **Skupienie na edukacji, nie diagnozie:** cały system działa jako filtr i porządkujący asystent, nie jako narzędzie medyczne.

---

## Wnioski

MVP skupia się na fundamentalnym problemie — potrzebie szybkiej i zrozumiałej informacji medycznej bez rozbudowanej infrastruktury i obaw o prywatność. Został dobrany tak, aby dostarczyć natychmiastową wartość, jednocześnie pozwalając przetestować kluczowe hipotezy oraz przygotować grunt pod przyszłe moduły kliniczne i integracyjne.
