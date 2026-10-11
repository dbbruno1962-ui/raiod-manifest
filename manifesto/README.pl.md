[English](README.en.md) · [Italiano](README.it.md) · [Français](README.fr.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Română](README.ro.md) · **Polski**

> **Status tłumaczenia:** pełne tłumaczenie wersji 0.2; potrzebna jest techniczna korekta native speakera. Do tego czasu tekstem odniesienia jest [wersja włoska](README.it.md).

# R.AI.O.D.
**Research AI Open Source Developers**  
*Rozproszona inteligencja · Wspólna wiedza · Otwarte źródła*

## Wstępny manifest i plan działania — v0.2

### Wizja
R.AI.O.D. to propozycja otwartej, społecznościowej inicjatywy non-profit badającej, czy z istniejących zasobów obliczeniowych można zbudować rozproszoną infrastrukturę AI. Nieużywane komputery, stacje robocze, małe serwery i różnorodne urządzenia mogłyby uczestniczyć dobrowolnie, zachowując lokalną kontrolę nad zasobami i danymi.

Celem nie jest naśladowanie komercyjnego centrum danych ani obietnica „globalnej AI”. Chodzi o sprawdzenie w powtarzalnych eksperymentach architektury opartej na obliczeniach rozproszonych, wspólnej wiedzy i—tylko po wykazaniu trwałości—uczeniu kooperacyjnym. Hipotezy, prototypy i zweryfikowane wyniki pozostają rozdzielone. Bezpieczeństwo, prywatność, energia, zarządzanie i użyteczność muszą być mierzone.

### Strategia C — minimalny rozwój równoległy
Wersja 0.2 rozwija równocześnie dwa nierozłączne składniki:

1. **Minimalny worker**, wykonujący wyłącznie ograniczone, zadeklarowane i powtarzalne zadania, z odwoływalną zgodą, lokalną kontrolą oraz jawnymi limitami CPU, pamięci, miejsca, sieci i czasu.
2. **Weryfikowalny rejestr zadań**, zapisujący identyfikator, specyfikację, wejścia, wersję oprogramowania, przydział, stan, wyniki, dowody weryfikacji i czasy bez zbędnych danych osobowych.

Worker bez rejestru dawałby wyniki trudne do audytu; rejestr bez workera pozostałby teorią. Wspólny rozwój pozwala wcześnie badać niezawodność, pochodzenie i powtarzalność. Lekki koordynator może przydzielać zadania, lecz nie może posiadać lokalnych danych ani stać się nieudokumentowanym punktem zaufania.

### Pierwszy weryfikowalny eksperyment
Pierwszym celem nie jest uruchamianie ani trenowanie dużych modeli. Należy wykazać, że kilka różnych węzłów potrafi wykonać nieszkodliwe, niezależne zadanie, zatrzymać się i wznowić pracę, wytworzyć identyfikowalne wyniki oraz umożliwić niezależną weryfikację. Trzeba zapisywać specyfikację, skróty artefaktów, wersje i wynik weryfikacji. Logi muszą być minimalne i wolne od sekretów oraz danych osobowych.

## Plan działania

### Faza 0 — Dobrowolne zainteresowanie i inwentaryzacja
- Publikacja manifestu i zbieranie niewiążących deklaracji zainteresowania.
- Anonimowy lub pseudonimowy spis sprzętu, umiejętności, łączności, dostępności i energii.
- Określenie metryk, modelu zagrożeń, wstępnych zasad zarządzania i kryteriów zatrzymania.

**Oczekiwany wynik:** realistyczny obraz zasobów i podlegający przeglądowi protokół eksperymentalny.

### Faza 1 — Minimalny worker i weryfikowalny rejestr
- Specyfikacja protokołu, formatu zadań i stanów rejestru.
- Budowa eksperymentalnego workera i koordynatora z izolacją i limitami.
- Obsługa przerw, kontrolowanego powielania, węzłów offline i błędnych wyników.
- Niezależna weryfikacja wyników oraz pomiar wydajności, sieci i energii.

**Oczekiwany wynik:** powtarzalny dowód kontrolowanej współpracy małej grupy komputerów.

### Faza 2 — Dobrowolna sieć rozproszona
- Kontrolowane przyjmowanie zdalnych węzłów przez uwierzytelnioną i szyfrowaną komunikację.
- Planowanie według możliwości, dostępności i lokalnych preferencji.
- Izolacja, weryfikowalne aktualizacje, odwołanie i reakcja na incydenty.
- Badanie zawodnych węzłów, fałszywych wyników i niedostępności.

**Oczekiwany wynik:** sieć eksperymentalna z nieregularnymi uczestnikami bez utraty lokalnej kontroli i weryfikowalności.

### Faza 3 — Kooperacyjna pamięć i wiedza
- Utrzymywanie pamięci lokalnie i dzielenie się wiedzą wyłącznie jawnie i dobrowolnie.
- Rejestrowanie pochodzenia, zgody, wersji, dowodów i warunków ponownego użycia.
- Walidacja i deduplikacja wkładów oraz możliwość korekty lub odwołania, gdy ma zastosowanie.
- Ocena integracji z otwartymi modelami i narzędziami AI.

**Oczekiwany wynik:** kooperacyjna baza wiedzy bez automatycznej centralizacji prywatnych danych.

### Faza 4 — Badania nad uczeniem rozproszonym
- Ocena uczenia federacyjnego i technik zgodnych z dostępnym sprzętem.
- Badanie agregacji, synchronizacji, ataków, prywatności i ochrony wkładów.
- Porównanie zmierzonych korzyści z kosztami energii, obliczeń i sieci.

**Oczekiwany wynik:** eksperymentalne dowody użytecznych i trwałych form uczenia kooperacyjnego.

Ukończenie fazy nie gwarantuje wykonalności następnej. Każda faza może zakończyć się udokumentowanym wynikiem negatywnym.

## Orientacyjne wymagania początkowego workera

| Zasób | Minimum eksperymentalne | Zalecane |
|---|---|---|
| CPU | x86-64 lub ARM64, 2 rdzenie | 4+ rdzenie |
| RAM | 2 GB | 8 GB lub więcej |
| Wolne miejsce | 5 GB | 20 GB lub więcej |
| System | Linux 64-bit | aktualny Linux |
| Sieć | połączenie wychodzące | stabilne połączenie |
| GPU | niewymagane | opcjonalne |
| Dostępność | okazjonalna | kilka godzin dziennie |

Progi dotyczą lekkich, niezależnych zadań początkowych, a nie dużych modeli językowych. Testy mogą je zmienić; słabszy sprzęt również można zgłosić do przyszłych ról pomocniczych.

## Zasady podstawowe
1. Udział wolny, świadomy i odwoływalny.
2. Otwarcie dokumentowane kod, protokoły i decyzje; jawne licencje pozostają do wyboru.
3. Lokalna własność i kontrola zasobów.
4. Minimalizacja danych i brak automatycznego zbierania danych osobowych.
5. Bezpieczeństwo od projektu, izolacja, pochodzenie i niezależna weryfikacja.
6. Ponowne użycie sprzętu tylko wtedy, gdy ma sens techniczny i energetyczny.
7. Publiczna dokumentacja, czytelne metryki i powtarzalne procedury.
8. Brak obowiązkowej zależności od jednego komercyjnego dostawcy AI.
9. Przejrzyste, podważalne zarządzanie odporne na koncentrację władzy.
10. Żadnych deklarowanych wyników ani korzyści bez proporcjonalnych dowodów.

## Zaproszenie
Zapraszamy osoby zainteresowane badaniami, rozwojem, bezpieczeństwem, tłumaczeniem, zarządzaniem, eksperymentami i krytyczną oceną. Na tym etapie nie są wymagane inwestycje, darowizny sprzętu ani instalacje.

**Ile zasobów i umiejętności moglibyśmy dobrowolnie połączyć, aby sprawdzić ten pomysł?**

*R.AI.O.D. — Od niewykorzystanej mocy obliczeniowej do wspólnej inteligencji.*
