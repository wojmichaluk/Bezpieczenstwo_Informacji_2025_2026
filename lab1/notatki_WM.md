## Działania przeciwko usługom chmurowym
- wykorzystanie danych uwierzytelniających pozyskanych ze środowiska lokalnego do prób uzyskania dostępu do usług chmurowych, takich jak Exchange, Teams czy SharePoint
- szczególne zainteresowanie plikami i wiadomościami, które dotyczą modernizacji sieci OT, prac technicznych prowadzonych w podmiotach
- próba poszerzenia uprawnień poprzez wykorzystanie błędnie skonfigurowanych uprawnień

## Analiza złośliwego oprogramowania
- głównym celem była nieodwracalna destrukcja danych, bez próby wymuszania okupu
- dwie kategorie: *DynoWiper* (skompilowane do pliku wykonywalnego) oraz *LazyWiper* (napisane w PowerShellu)

### DynoWiper
- odnaleziono cztery próbki działające w podobny sposób --wstaw tabelę 1--
- wersje A i B różnią się tym, że w wersji B funkcja wyłączania komputera (`ExitWindowsEx`) została usunięta, a dodano wywołanie funkcji `Sleep(5000)` między
etapami uszkadzania i usuwania plików
- pliki w wersji A różnią się jedynie ocenzurowaną ścieżką PDB w wersji *dynacom_update.exe* (ta ścieżka to
```C:\Users\vagrant\Documents\Visual Studio 2013\Projects\Source\Release\Source.pdb```)
- pliki w wersji B różnią się jedynie czasem kompilacji
- operacje wykonywane przez złośliwe oprogramowanie:
- - inicjalizacja generatora liczb losowych
- - uszkodzenie danych w systemie plików
- - usunięcie plików na dysku
- - zakończenie pracy (shutdown) komputera - tylko wersja A
- funkcja main w wersji A --wstaw rysunek 24--
- funkcja main w wersji B --wstaw rysunek 25--
- jako generatora liczb losowych użyto algorytmu Mersenne Twister, który nie nadaje się do zastosowań kryptograficznych, ale wręcz uniemożliwia odzyskanie danych
- najważniejszy fragment funkcji uszkadzających i usuwających dane (`WipeCorruptData` oraz `WipeEraseFiles`) --wstaw rysunek 26--:
- funkcja `ScanLogicalDrive` tworzy listę dysków widocznych dla systemu, a następnie dla każdego dysku wykonywane jest rekursywne uszkadzanie/usuwanie plików
- każdy katalog przeglądamy następująco --wstaw rysunek 27--:
- - jeśli przeglądany element to plik, uszkadzamy go
- - jeśli przeglądany element to katalog, przeglądamy go rekursywnie
- - wyjątkami są katalogi:
- - - system32
- - - windows
- - - program files
- - - program files(x86) - tutaj literówka ze strony atakującego, bo powinna być spacja po "files"
- - - temp
- - - recycle.bin
- - - $recycle.bin
- - - boot
- - - perflogs
- - - appdata
- - - documents and settings
- procedura uszkadzania pliku - nadpisywanie fragmentami 16-bajtowymi poprzez wielokrotne wywołania funkcji `SetFilePointerEx` oraz `WriteFile` --wstaw rysunek 28--
- ilość fragmentów do nadpisania oraz nadpisywane bajty są generowane losowo, przy czym:
- - zawsze nadpisywany jest początek pliku
- - program zawsze zapisuje co najmniej 16 bajtów, nawet jeśli uszkadzany plik był mniejszy albo pusty
- - im większy plik, tym więcej miejsc do nadpisania, ale nigdy nie więcej niż 4096
- taki sposób znacznie przyspiesza proces uszkadzania plików w porównaniu do nadpisania całego pliku
- program zmienia atrybuty uprawnień każdego pliku poprzez wywołanie `SetFileAtributesEx` z parametrem **FILE_ATTRIBUTE_NORMAL**
- do usuwania plików używana jest funkcja `DeleteFileW`
- program nie ma żadnej funkcji persystencji - nie próbuje się uruchomić po restarcie komputera
- program nie komunikuje się z żadnym serwerem C2
- program nie wywołuje żadnych poleceń shellowych w systemie
- program nie podejmuje próby ukrycia działania przed oprogramowaniem antywirusowym

### LazyWiper
- skrypt nadpisuje pliki pseudolosowymi ciągami 32 bajtów umieszczanymi co 16 bajtów, wykorzystuje do tego funkcję `WriteRandomBytes` --wstaw rysunek 29--
- ta funkcja ma inny układ kodu oraz styl pisania od reszty skryptu, zawiera "pozbawione sensu komentarze, których prawdopodobnie nie umieściłby żaden programista"; została prawdopodobnie wygenerowana przez LLM
- ze względu na sposób wykonywania operacji plikowych taki sposób uszkadzania pliku jest dużo wolniejszy niż nadpisanie całego pliku
- ta funkcja jest uruchamiana dla plików o rozszerzeniach --wstaw screenshot ze strony 33--

### Sposób dystrybucji wiperów
- w incydencie dotyczącym farm OZE złośliwe oprogramowanie zostało uruchomione bezpośrednio na maszynie HMI, a w pozostałych przypadkach zostało rozdystrybuowane w domenie AD poprzez skrypt PowerShell dystrybuujący malware --wstaw rysunek 31--
- celem skryptu jest stworzenie zadania GPO poprzez następujące kroki:
- - wykonanie backupu obecnej polityki GPO "Default Domain Policy"
- - modyfikacja `GPOGUID`, zmiana `DisplayName` na "Custom Domain Policy" oraz zmiana `MachineVersionNumber` na "262148"
- - zdefiniowanie zadania *ScheduledTask*, które uruchamia się z prawami **NT AUTHORITY**, uruchamia wgrany wcześniej plik do współdzielonego katalogu oraz usuwa samo siebie (komenda `schtasks.exe /delete /TN "Custom GPO Task" /F`)
- - przywrócenie utworzonego i zmodyfikowanego backupu, który tworzy powyżej zdefiniowane zadanie
- - usunięcie plików `C:\Windows\Temp\manifest.xml` oraz `C:\Windows\Temp\{$backupId}\*`.
- skrypt sam w sobie jest prosty i nie ma wielu unikalnych cech charakterystycznych poza nazwą polityki ("Custom Domain Policy"), nazwą tworzonego zadania ("Custom GPO Task") oraz GUID-em filtra tworzonego zadania

## Atrybucja
- analiza bezpośredniej infrastruktury wskazała, że atakujący wykorzystał przejęte serwery VPS oraz przejęte routery Cisco
- porównanie charakterystyki urządzeń wykazało, że zrekonstruowana komunikacja pomiędzy urządzeniami pokrywa się w znacznym stopniu z opisem Cisco i FBI oraz że jest wykorzystywana przez klaster aktywności znany jako "Static Tundra", "Berserk Bear", "Ghost Blizzard" czy "Dragonfly"
- duże zainteresowanie sektorem energetycznym oraz posiadanie zdolności w atakowaniu urządzeń przemysłowych
- infrastruktura użyta do uzyskania początkowego dostępu, kradzieży danych z systemów, zestawienia tuneli VPN użytych do uruchomienia złośliwego oprogramowania oraz do prób uszkodzenia dysków macierzy RAID serwera pokrywa się z infrastrukturą "Static Tundra"
- złośliwe oprogramowanie *DynoWiper* zawiera podobieństwo do narzędzi typu wiper związanych z klastrem aktywności "Sandworm" / "SeashellBlizzard", ale zakres podobieństwa jest niski
- skrypt PowerShell użyty do uruchomenia *DynoWiper* wykorzystuje tę samą technikę co narzędzia związane z klastrem "Sandworm" (wykorzystywane w przeszłości do uruchomienia m.in. wiperów *ArguePatch* czy *RansomBoggs*), ale jego kod źródłowy nie zawiera części wspólnych z tymi narzędziami
- skrypt *LazyWiper* został prawdopodobnie w znacznej części wygenerowany przez LLM i nie zawiera cech charakterystycznych
- aktor historycznie wielokrotnie prowadził działania destrukcyjne na Ukrainie (w tym wobec podmiotów branży energetycznej - BlackEnergy) oraz przeciwko podmiotom w Polsce, np. PrestigeRansomware
- nie można jednoznacznie określić, czy aktor stojący za zbiorem aktywności "Sandworm" w jakimkolwiek stopniu współuczestniczył w ataku

## Wskaźniki kompromitacji (IoC)
- w celu umożliwienia niezależnej analizy, omówione pliki zostały umieszczone na portalach służących do analizy i współdzielenia złośliwego oprogramowania; są dostępne do pobrania na stronie https://mwdb.cert.pl
- pliku *dynacom_update.ps1* nie udało się uzyskać do analizy; jest to prawdopodobnie pierwotna wersja skryptu PowerShell dystrybuującego *DynoWiper*
- wskaźniki sieciowe dotyczą głównie logowań do VPN oraz wskazują adresy IP przejętych serwerów

### MITRE ATT&CK Enterprise (1) i MITRE ATT&CK ICS (2)
- MITRE ATT&CK to baza wiedzy dotycząca taktyk i technik stosowanych przez hakerów, oparta na realnych obserwacjach
- kategorie technik:
- - uzyskanie początkowego dostępu
- - uruchomienie
- - persystencja
- - eskalacja uprawnień
- - unikanie wykrycia
- - dostęp do danych uwierzytelniających
- - rozeznanie w infrastrukturze
- - poruszanie się pomiędzy urządzeniami
- - zbieranie informacji
- - command and control
- - eksfiltracja
- - wpływ

### MITRE ATT&CK ICS
- kategorie technik:
- - uzyskanie początkowego dostępu
- - uruchomienie
- - persystencja
- - rozeznanie w infrastrukturze
- - poruszanie się pomiędzy urządzeniami
- - zbieranie informacji
- - inhibit response function
- - zakłócenie procesu sterowania
- - wpływ
