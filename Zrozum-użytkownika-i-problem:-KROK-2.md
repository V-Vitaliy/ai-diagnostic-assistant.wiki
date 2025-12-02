
## Cel
Wyekstrahować z dostępnych person i map empatii powtarzalne pain-points, priorytetyzować je i sformułować krótkie scenariusze użycia oraz testowalne hipotezy wartości.
**Efekt:** Konkretne wejście do KROK 3 (Problem Statement + wybór MVP).

## Źródła
* **6 Person i mapy empatii (Figma):** Wykorzystano cytaty i fragmenty jako dowody.
* **Notatki:** Wyzwania, oczekiwania, propozycje wartości.
* **Dokumentacja:** Istniejący dokument projektowy.

---

## Krótkie podsumowanie sytuacji
Studenci, pacjenci oraz personel medyczny korzystają z rozproszonych i nieprzejrzystych kanałów komunikacji. Brak szybkiego, bezpiecznego i spersonalizowanego kanału do konsultacji powoduje opóźnienia, utratę kontroli nad historią zdarzeń („książka pacjenta”) oraz obawy o prywatność i koszty. Konsekwencją jest strata czasu, zwiększone obciążenie personelu i niższe zaufanie użytkowników do procesu opieki.

---

## Zidentyfikowane Pain Points (Zagregowane)

1.  **Brak zaufania i prywatność:** Obawy o RODO i przejrzystość przetwarzania danych (*Adam, Anna*).
2.  **Opóźnienia:** Długi czas oczekiwania na opis badania i odpowiedź (*Marek, Piotr*).
3.  **Fragmentacja:** Rozproszone kanały i trudność w odnalezieniu historii choroby (*Agnieszka, Maria*).
4.  **Brak jasności:** Skomplikowany żargon medyczny niezrozumiały dla pacjenta (*Agnieszka, Maria*).
5.  **Brak personalizacji:** Ogólne rekomendacje zamiast dopasowanych do pacjenta (*Marek, Agnieszka*).
6.  **Koszty:** Wysokie koszty operacyjne teleradiologii (*Piotr*).
7.  **Redundancja danych:** Wielokrotne podawanie tych samych informacji, brak centralnej „książki pacjenta” (*Maria, Agnieszka*).
8.  **Bariery techniczne:** Problemy z integracją z systemami szpitalnymi (HIS) i stabilnością (*Adam*).

---

## Scenariusze Użycia

### Scenariusz A — Szybka konsultacja pacjenta po badaniu
* **Kontekst:** Pacjent otrzymał wynik i potrzebuje natychmiastowej interpretacji.
* **Aktor:** Pacjent (Agnieszka / Maria).
* **Oczekiwany rezultat:** Odpowiedź w zrozumiałym języku bez konieczności skomplikowanej rejestracji.
* **Metryka sukcesu:** Czas do pierwszej odpowiedzi ≤ 2 godziny.

### Scenariusz B — Lekarz POZ potrzebuje triage dla RTG
* **Kontekst:** Lekarz ma 15 minut na wizytę i nie jest pewien interpretacji RTG.
* **Aktor:** Lekarz POZ (Marek).
* **Oczekiwany rezultat:** System sugeruje „PILNE / NIEPILNE” i wskazówki co dalej.
* **Metryka sukcesu:** Redukcja liczby niepotrzebnych skierowań o ≥30% w pilotażu.

### Scenariusz C — Administrator / IT weryfikuje integrację
* **Kontekst:** Dział IT musi zaakceptować wdrożenie w szpitalu.
* **Aktor:** Administrator IT (Adam).
* **Oczekiwany rezultat:** Udokumentowane zgodności RODO, opcja on-premise, audytowalność logów.
* **Metryka sukcesu:** Spełnienie wymogów audytu bezpieczeństwa wstępnego.

### Scenariusz D — Właściciel kliniki monitoruje ROI
* **Kontekst:** Menedżer ocenia wpływ na koszty outsourcingu opisów.
* **Aktor:** Właściciel sieci klinik (Piotr).
* **Oczekiwany rezultat:** Widoczne KPI: skrócenie czasu opisu, redukcja kosztów teleradiologii.
* **Metryka sukcesu:** ROI ≤ 18 miesięcy.

---

## Hipotezy Wartości (Testowalne)

1.  **Czat + natychmiastowe odpowiedzi:** Wbudowany, zabezpieczony czat skróci średni czas od zgłoszenia do rozwiązania o ≥50%
2.  **Książka pacjenta:** Centralna historia medyczna zmniejszy liczbę kroków potrzebnych do odnalezienia dokumentu do ≤3
3.  **Personalizacja i triage:** Automatyczne dopasowanie rekomendacji zmniejszy liczbę follow-upów i niepotrzebnych skierowań o ≥30%

---

## Wymagania Niefunkcjonalne i Zaufaniowe

* **Zgodność z RODO:** Szyfrowanie danych w tranzycie i spoczynku.
* **Instalacja:** Opcja on-premise dla placówek wymagających lokalnych serwerów.
* **Audytowalność:** Pełne logi dostępne dla administratora.
* **Dostępność:** Podstawowa zgodność z WCAG.
* **Przejrzystość:** Jasna informacja o zakresie usługi i kosztach.

---

## Dowody (Cytaty z Person)

> "Muszę mieć 100% pewności, zanim podpiszę raport." — **Dr Anna**

> "Musi być proste w obsłudze, bez szkoleń." — **Dr Marek**

> "Nic nie rozumiem z tego opisu. Czy to rak?" — **Agnieszka**

> "Potrzebuję prostej odpowiedzi: co mam teraz zrobić?" — **Maria**

> "Czy to rozwiązanie jest zgodne z RODO? Gdzie są serwery?" — **Adam**

> "Proszę mi pokazać ROI z tego AI." — **Piotr**