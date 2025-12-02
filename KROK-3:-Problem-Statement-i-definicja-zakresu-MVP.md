
# **Problem Statement (wersja bezpieczna i neutralna)**

Użytkownicy potrzebują prostego narzędzia, które porządkuje informacje o objawach, eliminuje niejasności i pozwala szybko zorientować się, jakie działania są zasadne. Obecne sposoby szukania informacji — wyszukiwarki, fora, fragmentaryczne notatki — powodują chaos, opóźnienia i sprzyjają błędnym decyzjom.
Brakuje jednego miejsca, które dostarcza krótką interpretację, podstawowy triage oraz uporządkowaną historię interakcji — **bez tworzenia pełnej dokumentacji medycznej i bez konieczności budowania ciężkiej infrastruktury**.

---

# **Cele Produktowe (priorytetowane)**

1. **Szybka interpretacja objawów** — zwięzłe wyjaśnienie, co może oznaczać opis użytkownika.
2. **Uporządkowana komunikacja** — jedno miejsce kontaktu zamiast wielu niespójnych źródeł.
3. **Minimalna historia interakcji** — krótki wgląd w poprzednie rozmowy, bez gromadzenia pełnych danych zdrowotnych.
4. **Podstawowy triage** — trzy poziomy pilności z krótkim uzasadnieniem.
5. **Przejrzystość działania narzędzia** — jasne granice funkcjonalne, zrozumiała informacja o tym, czego system nie robi.

---

# **Zakres MVP**

### **1. Moduł konsultacji tekstowej**

* wpis objawów przez użytkownika
* generowana odpowiedź o ustrukturyzowanej formie
* krótkie zalecenia dalszych kroków niewymagające interpretacji medycznej
* stały szablon komunikacji, który zapobiega nadinterpretacjom

### **2. Podstawowy triage**

* trzy poziomy pilności: **NIEPILNE / PILNE / BARDZO PILNE**
* krótkie uzasadnienie w oparciu o opisane objawy
* zero elementów zastępujących decyzję kliniczną

### **3. Minimalna historia interakcji**

* lista ostatnich konsultacji w obrębie trwającej sesji
* przejrzysty zapis rozmowy bez jakiegokolwiek budowania dokumentacji medycznej
* projekt celowo redukcyjny, nie magazynowy

### **4. Warstwa zaufania w wersji podstawowej**

* prosty opis zasad działania narzędzia (charakter edukacyjny, ograniczenia)
* komunikaty o braku charakteru diagnostycznego
* zachowanie minimalnej sesji bez budowania trwałych profili użytkowników

---

# **TO DO LATER (celowo niewłączone do MVP)**

1. Integracje z systemami medycznymi (HIS, RIS, PACS).
2. Rozszerzona warstwa bezpieczeństwa i ochrony danych.
3. Własna infrastruktura, dedykowane środowiska, pełne logowanie operacyjne.
4. Zaawansowane moduły rekomendacji terapeutycznych.
5. Tworzenie kont, rejestracja, trwałe przechowywanie historii.
6. Moduły wizualne i kompleksowe UI.
7. Wideokonsultacje, raporty kliniczne, panel administracyjny.

---

# **Uzasadnienie wyboru zakresu MVP**

* umożliwia sprawdzenie realnych zachowań użytkowników w warunkach niskiego ryzyka
* unika jakichkolwiek elementów wymagających rozbudowanej ochrony danych
* nie wprowadza funkcji o charakterze medyczno-decyzyjnym
* pozwala zebrać wystarczającą liczbę scenariuszy użycia, aby zaplanować **Krok 4**
* utrzymuje projekt w pełnym zakresie edukacyjnym i demonstracyjnym

---

# **Kryteria sukcesu MVP**

1. Czas uzyskania pierwszej odpowiedzi ≤ 60 sekund.
2. 70% użytkowników ocenia odpowiedź jako „czytelną”.
3. Użytkownik rozumie, że system nie stawia diagnozy i nie przetwarza dokumentacji medycznej.
4. Liczba dopytań wynikających z niejasności odpowiedzi maleje o ≥30%.
5. Struktura triage jest przewidywalna i powtarzalna w ≥90% przypadków.

---

# **Hipotezy do walidacji**

1. Użytkownik akceptuje brak kont i brak trwałej historii, jeśli dostaje natychmiastową odpowiedź.
2. Podstawowy triage obniża liczbę pytań „co dalej?” o co najmniej 50%.
3. Stała, powtarzalna forma odpowiedzi podnosi zaufanie o ≥20% w testach ankietowych.

---

# **Decyzje projektowe**

* **Jedno wejście do systemu** — uproszczony czat bez obciążającej warstwy nawigacyjnej.
* **Jeden szablon odpowiedzi** — objawy → interpretacja → triage → ograniczenia → kolejne kroki.
* **Zasada minimalizacji danych** — sesja tymczasowa, brak gromadzenia wrażliwych informacji.
* **Charakter edukacyjny** — system działa jak filtr i porządkujący asystent.

