# Symulator wystąpień publicznych

## Część I: Informacje ogólne

### Nazwa aplikacji
**AulaVR**

### Klient
- Uczelnie i szkoły (ćwiczenie obron, prezentacji projektów, wystąpień).
- Firmy szkoleniowe i działy HR/L&D (szkolenia z umiejętności miękkich, przygotowanie do pitchy i spotkań z klientem).
- Model przychodu: licencja instytucjonalna (abonament za stanowisko lub liczbę użytkowników), płatne pakiety DLC (sale - inne sceny / poziomy, publiczność przystosowana pod konkretną branże - scenariusze).

### Docelowy odbiorca
- Studenci przygotowujący się do prezentacji i obron.
- Pracownicy, którzy muszą prezentować wyniki lub pitche.
- Osoby z tremą przed wystąpieniami publicznymi.
- Osoby ćwiczące wystąpienia w języku obcym.

### Docelowe urządzenia
- Komputer stacjonarny/laptop z systemem Windows lub Linux.
- Gogle VR podłączone do komputera (PCVR, OpenXR), z kontrolerami.
- Tryb bez gogli (mysz + klawiatura) na potrzeby rozwoju, testów i demonstracji.

### Cel aplikacji/gry
Umożliwić użytkownikowi przećwiczenie prezentacji (z własnymi slajdami) przed wirtualną publicznością, w środowisku z niespodziewanymi problemami technicznymi i pytaniami z sali, a na końcu otrzymać ocenę techniczną (mikrofon, płynność) i merytoryczną (zgodność z materiałem).

### Cel ogólny (problem)
- Trema przed publicznością jest powszechna, a okazji do realistycznego treningu jest mało.
- Prezentujący często nie są przygotowani na sytuacje niestandardowe: awarię sprzętu, pytania z sali, przerwanie toku wypowiedzi.
- Aplikacja daje bezpieczne i powtarzalne środowisko z oceną prezentacji przez automatycznego sędziego.

### Uzasadnienie
- **Zalety XR:** poczucie obecności w sali i realna reakcja na "wzrok publiczności", pełna kontrola nad scenariuszem, powtarzalność bez kosztów organizacji publiczności, naturalna interakcja (chwytanie, wskazywanie laserem, podłączanie kabla). Daje to poczucie fizycznej obecności w danym miejscu.

- **Przewaga nad alternatywami:** nagranie wideo nie daje presji, ćwiczenie z ludźmi jest trudne logistycznie, a klasyczny trener jest drogi.

- **Wartość dodana:** narrator i sędzia oparty na LLM zadaje pytania dopasowane do konkretnych slajdów użytkownika (a dodatkowo usuwa problem wynikający z różnic językowych), więc każda sesja jest inna i nie wymaga ręcznego pisania scenariuszy od zera.

- **Ograniczenia:** wymagany sprzęt VR, ograniczony realizm avatarów (uproszczone), możliwy dyskomfort przy długim noszeniu gogli lub zmęczenie. Zależność od jakości modelu LLM. Ograniczamy je stylem low-poly, krótkimi sesjami i trybem bez gogli.

- **Argument biznesowy:** niski koszt wytworzenia (jedna sala, proste modele), skalowalność przez nowe scenariusze i sale. Możliwy dalszy rozwój przez dodawanie contentu do aplikacji.

### Ryzyka wdrażania rozwiązania
- **Małe doświadczenie z VR:** Praca najpierw ograniczona do symulatora XR.

- **Dostępność gogli:** Możliwe wypożyczenie, natomiast jako opcja domyślna tryb bez gogli (mysz / symulator).

- **Jakość i koszt LLM:** halucynacje, opóźnienia odpowiedzi, musi być dostęp do API. Możemy ograniczyć zakres zadań LLM lub przygotować listę pytań jako fallback, kontekst ograniczony do tekstu slajdów. Tutaj na pewno trzeba zrobić research jaki LLM byłby dobry pod kątem stworzenia dema.

- **Rozpoznawanie mowy:** potrzebna transkrypcja audio -> tekst, wymaga zasobów i może się mylić przy akcencie i szumie.

- **Prywatność:** slajdy i głos użytkownika trafiają do modelu. Przetwarzanie lokalne lub wyraźna zgoda na przetwarzanie danych (i konkretnie piszemy jaki model używamy), brak trwałego zapisu.

- **Wydajność:** ograniczenie liczby avatarów i poligonów. prosty LLM, raczej nie będziemy wdrażać własnego tylko weźmiemy jakiś prosty transformer.

- **Choroba symulacyjna:** teleportacja zamiast płynnego chodzenia.

- **Ocena merytoryczna jest subiektywna:** wynik LLM traktujemy jako wskazówkę, nie jako obiektywną ocenę.

## Część II: Aspekt wyglądu docelowego rozwiązania

- Jedna sala (aula lub pokój konferencyjny), w której użytkownik prezentuje slajdy na ekranie/projektorze.
- Proste avatary publiczności z ikonami emocji nad głowami (zainteresowanie, znudzenie, zdziwienie). Mogą być jakieś pikselkowe emotki.

### Dźwięk
- Publiczność reaguje dźwiękowo: oklaski, ziewanie, szmer, kaszel. Tutaj dać jakiś bank dźwięków z którego skorzystamy. Najlepiej jakieś open source audio.
- Narrator LLM czyta pytania z sali (synteza mowy, TTS dla modelu).
- Dźwięk przestrzenny 3D, delikatny pogłos sali.
- Sygnały dźwiękowe awarii (trzask mikrofonu, brak sygnału z projektora).

### Przewodni temat wizualny
Aula uniwersytecka lub pokój konferencyjny: scena, ekran/projektor, podium lub stół, rzędy krzeseł. Naprawdę prosta scena na demo, wystarczy aby były to elementy odróżnialne.

### Styl wizualny
- Proste modele 3D o niskiej złożoności (low-poly), mogą być stylizowane, bez dążenia do fotorealizmu.
- Uzasadnienie: lepsza wydajność, spójny wygląd z darmowymi zasobami, brak efektu uncanny valley. Jednocześnie im mniej pracy na assety a więcej na implementację tym lepiej.
- Czytelne ikony emocji nad avatarami zamiast skomplikowanej mimiki twarzy. Bez viseamsów, za dużo roboty na teraz.
- Wskazówki: zepsute elementy otoczenia (projektor, mikrofon - dać jakiś wykrzynik) są wizualnie sygnalizowane i można je naprawić. Po prostu interakcja z zesputym urządzeniem na zasadzie najechać sprzęt i kliknąć.

## Część III: Scenariusz/Gameplay

Użytkownik wgrywa slajdy (PDF - Albo jak będzie prościej inny format, musi być coś co załaduje plik), jest już na sali, może sprawdzić sprzęt, wygłasza prezentację i odpowiada na pytania z sali, które pojawiają się w trakcie 10 minutowej prezentacji (licznik / prosty zegarek jako część interfejsu użytkownika?). Aplikacja mierzy głośność i pauzy w mowie, a narrator LLM zadaje pytania na podstawie slajdów i wypowiedzi. Na koniec sędzia LLM ocenia zgodność prezentacji z materiałem. Prosta ocena merytoryczna - czy na temat czy nie.

### Elementy rozgrywki
- Mikrofon (do sprawdzenia i włączenia przed startem). (To są detale, jak nie da rady to przynajmniej aby fundament zadziałał)
- Projektor z kablem do podłączenia. (Również detal, ale nice to have).
- Wskaźnik laserowy / albo jakiś kijek do pokazywania. Interaktywny element środowiska basically.
- Losowe awarie: mikrofon (brak dzwieku - (jakis visual clue dac) od uzytkownika), brak slajdów (projektor sie wylaczyl).
- Publiczność z emocjami zależnymi od zachowania użytkownika.

### Mechanika gry/aplikacji
1. **Przygotowanie:** wgranie PDF, sprawdzenie mikrofonu, podłączenie projektora.
2. **Prezentacja:** użytkownik mówi i zmienia slajdy. Aplikacja mierzy głośność  i wykrywa ciszę/pauzy.
3. **Reakcje publiczności:** długie pauzy, zbyt cichy głos lub mówienie nie na temat pogarszają nastrój sali (ziewanie), a dobra prezentacja poprawia go (kiwanie głową, oklaski albo jakieś emotki).
4. **Pytania z sali:** LLM generuje pytania na podstawie treści slajdów i transkrypcji, a narrator odczytuje je głosem. ALBO - Jest ekran na którym pojawia się tekst z wygenerowanym pytaniem (wersja prostsza).
5. **Ocena końcowa:** sędzia LLM porównuje treść wypowiedzi (transkrypcja) z materiałem ze slajdów oraz z odpowiedziami na pytania.
6. **Awarie:** w trakcie sesji losowo psuje się element sprzętu, a użytkownik musi go naprawić (np. ponownie podłączyć kabel), zanim będzie mógł kontynuować.

### Punktacje/osiągnięcia
- Wynik w kategoriach: ocena merytoryczna (sędzia LLM), głośność i wyraźność, płynność (liczba i długość pauz), reakcja na awarie i pytania.
- Osiągnięcia, np. "Prezentacja na 5", "Złota rączka".
- **Easter egg:** popsucie wszystkich elementów sali w jednej sesji "brak sygnału".

### Mechanika interfejsu użytkownika
- UI: menu wyboru i wgrywania slajdów jako tablet lub tablica w sali, może być też zegar tam.
- Slajdy na ekranie za plecami prezentera, mały wskaźnik głośności i statusu mikrofonu.
- Ekran podsumowania z wynikami po zakończeniu sesji.
- Menu obsługiwane wskaźnikiem (kontroler VR lub mysz).

### Sposób nawigacji
- Teleportacja po scenie: wskazanie miejsca kontrolerem lub myszką i potwierdzenie.
- Wskazywanie slajdów laserem / kijkiem (kontroler lub mysz), zmiana slajdów przyciskiem.

### Zaplanowane/zaprojektowane możliwe interakcje
- Chwytanie przedmiotów pomocniczych (wskaźnik laserowy, mikrofon, kabel projektora).
- Naprawa awarii (podłączenie kabla, włączenie mikrofonu).
- Zmiana slajdów i wskazywanie na ekranie.
- Interakcja z publicznością: reakcje avatarów, pytania z sali / tekst lub audio TTS.
- Odpowiadanie na pytania LLM głosem.
- Wgrywanie prezentacji PDF.

## Część IV: Docelowa platforma

- **Silnik:** Unity (LTS) z XR Interaction Toolkit i OpenXR. Myślę, że to po prostu się najlepiej sprawdzi w tym wypadku, nie celujemy w fotorealizm.
- **Platforma:** komputer stacjonarny/laptop z Windows lub Linux, gogle PCVR (OpenXR) lub tryb bez gogli (mysz + klawiatura) -> na tym będziemy pracować.
- **Środowisko pracy:** Windows, Linux, Unity Hub; testy w XR Device Simulator.
- **Komponenty dodatkowe:** biblioteka do renderowania PDF na tekstury, rozpoznawanie mowy (znaleźć bibliotekę do tego), LLM (API), TTS dla narratora.
