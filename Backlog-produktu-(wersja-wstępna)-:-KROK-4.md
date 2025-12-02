<html>
<body>
<h2>Cel</h2>
<p>Wybrać <strong>minimalny, ale kompletny</strong> zestaw funkcji, który rozwiązuje kluczowy problem z KROK 3 i umożliwia przetestowanie hipotez wartości. Priorytetyzacja oparta na:<br>
<strong>(1) wpływie na wartość</strong>, <strong>(2) krytyczności dla scenariuszy użycia</strong>, <strong>(3) kosztach wdrożenia</strong>, <strong>(4) wymaganiach zaufania/RODO</strong>.</p>
<hr>
<h2>Kryteria priorytetyzacji</h2>
<p><strong>MUST HAVE</strong> – absolutnie konieczne do przetestowania hipotez i realizacji głównego scenariusza.<br>
<strong>SHOULD HAVE</strong> – podnosi wartość MVP, ale nie jest krytyczne.<br>
<strong>COULD HAVE</strong> – opcjonalne dodatki, odkładane na później.<br>
<strong>WON’T HAVE (na MVP)</strong> – zbyt kosztowne, zbyt skomplikowane, niepotrzebne na tym etapie.</p>
<hr>
<h2>1. Lista funkcji (surowa, przed priorytetyzacją)</h2>
<ol>
<li>
<p>Wbudowany czat z natychmiastową odpowiedzią AI</p>
</li>
<li>
<p>Interpretacja wyników badań w języku zrozumiałym dla pacjenta</p>
</li>
<li>
<p>Strukturalna odpowiedź: „co to znaczy”, „co mam zrobić dalej”, „czy to pilne”</p>
</li>
<li>
<p>Triage dla lekarzy: PILNE / NIEPILNE</p>
</li>
<li>
<p>Książka pacjenta (lokalna historia zapytań)</p>
</li>
<li>
<p>Szyfrowanie i brak przechowywania danych na serwerze</p>
</li>
<li>
<p>Minimalny UI (jedna strona)</p>
</li>
<li>
<p>Tryb prywatny / brak chmury</p>
</li>
<li>
<p>Eksport PDF</p>
</li>
<li>
<p>Logowanie / SSO</p>
</li>
<li>
<p>Integracja z HIS / systemem szpitalnym</p>
</li>
<li>
<p>Analiza ROI / dashboard dla kierownika</p>
</li>
<li>
<p>Personalizacja odpowiedzi kontekstowych</p>
</li>
<li>
<p>Audytowalność logów</p>
</li>
<li>
<p>Konfiguracja on-premise</p>
</li>
</ol>
<hr>
<h2>2. Priorytetyzacja funkcji (twarda)</h2>
<h3><strong>MUST HAVE (wchodzi do MVP)</strong></h3>
<p>To jest <strong>rdzeń</strong>, bez którego MVP nie działa i nie da się przetestować hipotez.</p>
<ol>
<li>
<p><strong>Czat z odpowiedzią AI</strong></p>
</li>
<li>
<p><strong>Interpretacja wyników badań w prostym języku</strong></p>
</li>
<li>
<p><strong>Strukturalna odpowiedź</strong> („co to znaczy / co robić / kiedy pilne”)</p>
</li>
<li>
<p><strong>Szyfrowanie + brak przechowywania danych</strong> (podstawowe RODO)</p>
</li>
<li>
<p><strong>Minimalny UI</strong> (jednostronicowy interfejs)</p>
</li>
<li>
<p><strong>Lokalna książka pacjenta (historia interakcji tylko na urządzeniu)</strong></p>
</li>
<li>
<p><strong>Podstawowa personalizacja kontekstowa</strong> (bez danych medycznych)</p>
</li>
</ol>
<p><strong>Uzasadnienie:</strong><br>
Bez tego nie przetestujesz hipotez z KROK 3: czasu odpowiedzi, jasności informacji i redukcji follow-upów.</p>
<hr>
<h3><strong>SHOULD HAVE (druga kolejność)</strong></h3>
<p>Dają wartość, ale nie są krytyczne dla rdzenia.</p>
<ol>
<li>
<p><strong>Triage PILNE/NIEPILNE dla lekarzy</strong></p>
</li>
<li>
<p><strong>Konfiguracja on-premise</strong> (jako opcja instalacji)</p>
</li>
<li>
<p><strong>Audytowalność podstawowych logów technicznych</strong></p>
</li>
<li>
<p><strong>Prosty onboarding bez rejestracji</strong></p>
</li>
</ol>
<hr>
<h3><strong>COULD HAVE (opcjonalne)</strong></h3>
<p>Dojdą później, jeśli MVP zadziała.</p>
<ol>
<li>
<p>Eksport PDF</p>
</li>
<li>
<p>Tryb „wersja dla kliniki” z mini dashboardem</p>
</li>
<li>
<p>Ulepszone modele personalizacji</p>
</li>
<li>
<p>Minimalne statystyki użycia offline</p>
</li>
</ol>
<hr>
<h3><strong>WON’T HAVE (na MVP – odłożone)</strong></h3>
<p>Zbyt kosztowne lub niepotrzebne na tym etapie.</p>
<ol>
<li>
<p>Integracja z HIS</p>
</li>
<li>
<p>Zaawansowane workflow kliniczne</p>
</li>
<li>
<p>Rozbudowany panel administracyjny</p>
</li>
<li>
<p>Dashboard ROI dla kierownika</p>
</li>
<li>
<p>Obsługa wielu profili użytkownika na jednym koncie</p>
</li>
</ol>
<hr>
<h2>3. Wybrany zakres MVP (ostateczny)</h2>
<h3>MVP zawiera:</h3>
<p><strong>(1)</strong> Czat<br>
<strong>(2)</strong> Prosta interpretacja wyników<br>
<strong>(3)</strong> Strukturalna odpowiedź<br>
<strong>(4)</strong> Minimalny UI<br>
<strong>(5)</strong> Bezpieczeństwo: szyfrowanie + brak zapisu danych<br>
<strong>(6)</strong> Tryb prywatny<br>
<strong>(7)</strong> Lokalna historia zapytań<br>
<strong>(8)</strong> Podstawowa personalizacja kontekstowa</p>
<h3>MVP nie zawiera:</h3>
<ul>
<li>
<p>Integracji z HIS</p>
</li>
<li>
<p>Dashboardów</p>
</li>
<li>
<p>Zaawansowanego triage klinicznego (tylko podstawowe wskazówki)</p>
</li>
<li>
<p>Eksportów, PDF, paneli zarządczych</p>
</li>
<li>
<p>Zaawansowanego logowania i SSO</p>
</li>
</ul>
<hr>
<h2>4. Związek z hipotezami wartości (dowód wyboru)</h2>

Hipoteza | Jak adresuje ją MVP
-- | --
Skrócenie czasu odpowiedzi o 50% | Czat + generowanie natychmiastowych odpowiedzi
Zrozumiałość informacji | Interpretacja + struktura odpowiedzi
Redukcja follow-upów o 30% | Personalizacja kontekstowa + jasne wskazówki
Fragmentacja danych | Lokalna książka pacjenta
Zaufanie / RODO | Brak zapisu danych + szyfrowanie


<hr>
<h2>5. Rezultat etapu</h2>
<p>Zdefiniowany, jednoznaczny zakres MVP, ograniczony tylko do funkcji dających <strong>natychmiastową wartość</strong> i umożliwiających <strong>testowanie hipotez</strong>.</p></body></html><!--EndFragment-->
</body>
</html>