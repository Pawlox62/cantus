<p align="center"><img src="cantus.png" width="88" alt="Logo Cantus"></p>

# Cantus

**Przygotowanie repertuaru i prowadzenie śpiewu podczas liturgii.** Cantus to moja aplikacja dla Windows, którą zaprojektowałem z myślą o pracy organisty. Przed Mszą można ułożyć plan na konkretny dzień. Podczas śpiewu operator widzi repertuar i kolejność zwrotek, a uczestnicy na ekranie projektora widzą wybrany tekst. Prezentacją można też sterować z telefonu.

**[Pobierz instalator dla Windows x64](https://github.com/Pawlox62/cantus/releases/latest)** · [Wydania programu](https://github.com/Pawlox62/cantus/releases)

## Od planu Mszy do ostatniej zwrotki

1. **Wybierz dzień liturgiczny.** Asystent przygotowania Mszy uwzględnia okres liturgiczny i cykl czytań. Na przykład dla niedzieli Adwentu w roku A w pierwszej kolejności podpowiada z biblioteki psalmy oznaczone dla tego okresu i roku.
2. **Ułóż repertuar.** Przypisz pieśni do części Mszy, ustaw ich kolejność i zapisz plan. Cantus potrafi wskazać pustą pozycję psalmu lub rozbieżność między wybranym psalmem a danymi z lekcjonarza. Ostateczny wybór należy do osoby przygotowującej liturgię.
3. **Przygotuj przebieg pieśni.** Tekst można podzielić na zwrotki i refreny, a następnie ustawić kolejność ich wyświetlania. Ten sam refren może wracać po kolejnych zwrotkach bez powielania tekstu w bibliotece.
4. **Poprowadź prezentację.** Panel operatora i okno projektora mają osobne widoki. Po sparowaniu telefonu kodem QR można zmieniać slajdy z miejsca, z którego prowadzi się śpiew.

## Jak zbudowałem Cantus

| Zadanie projektowe | Rozwiązanie |
| --- | --- |
| Zgodność obrazu na projektorze z poleceniami operatora i pilota | Proces główny aplikacji utrzymuje wspólny stan prezentacji. Panel operatora, projektor i pilot korzystają z tej samej informacji o aktywnym slajdzie. Pilot komunikuje się przez WebSocket. |
| Dobór repertuaru do konkretnego dnia | Oddzieliłem reguły kalendarza i dopasowania psalmów od interfejsu. Testy obejmują m.in. wybór okresu i cyklu czytań, zgodność psalmu oraz wyjątki dla wybranych uroczystości. |
| Praca z własnym śpiewnikiem | Lokalna baza SQLite przechowuje repertuar. Program obsługuje import CSV, eksport pieśni i automatyczne kopie zapasowe. |
| Czytelność tekstu na drugim ekranie | Widok projektora dopasowuje wielkość tekstu do slajdu. Narzędzie kontroli czytelności pomaga operatorowi ocenić układ przed prezentacją. |

**Technologie:** Electron, TypeScript, React, Tailwind CSS, SQLite (sql.js), WebSocket. Instalator dla Windows powstaje przy użyciu electron-builder i NSIS.

## Instalacja

Na [stronie najnowszego wydania](https://github.com/Pawlox62/cantus/releases/latest) rozwiń **Assets**, pobierz plik z końcówką `-setup.exe` i uruchom instalator. Po instalacji otwórz **Cantus** z menu Start.

**Projekt i realizacja:** Paweł Peterwas.
