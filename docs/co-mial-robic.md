# Co miał robić minutnik

## Co robi

1. Program pozwala uruchomić minutnik Pomodoro z ustawialnym czasem pracy i przerwy.
2. Program pozwala przełączać odliczanie jednym przyciskiem między stanami Start i Pauza.
3. Program pozwala zatrzymać bieżącą sesję i przywrócić stan początkowy przyciskiem Reset.
4. Program pokazuje pozostały czas w formacie mm:ss.
5. Program pokazuje liczbę ukończonych cykli pracy.
6. Program po ukończeniu pracy automatycznie rozpoczyna odliczanie przerwy.
7. Program po ukończeniu przerwy automatycznie wraca do pracy.
8. Program pokazuje historię ukończonych cykli z godziną i numerem cyklu.

## Czego nie robi

1. Nie zapisuje czasu trwania sesji ani historii cykli po zamknięciu programu.
2. Nie odtwarza dźwięku ani innych alarmów.
3. Nie synchronizuje minutnika z innymi urządzeniami i nie prowadzi konta użytkownika.
4. Nie obsługuje automatycznie wielu pracujących i uruchomionych jednocześnie minutników.

## Po czym poznam

1. Kiedy skończy się dwadzieścia pięć minut pracy, to przerwa zaczyna się bez ponownego klikania.
2. Kiedy naciśnę Pauza podczas odliczania, to czas przestaje się zmieniać.
3. Kiedy naciśnę Reset podczas pracy, to timer wraca do ustawionego czasu pracy i zatrzymuje się.
4. Kiedy uzupełnię pola liczbami dodatnimi, to timer pokazuje czas jako mm:ss.
5. Kiedy ukończy się cykl pracy, to licznik cykli zwiększa się o jeden i pojawia się wpis w historii.

## Do ustalenia

1. Czy licznik cykli i historia mają być zerowane przy każdym naciśnięciu Reset, czy resetować tylko bieżący czas.
2. Czy po zresetowaniu przerwy wyświetlacz ma wrócić do pracy, czy pozostać w trybie przerwy.
3. Czy wartości ułamkowe mają być obsługiwane jako części minut i jak przeliczać je na sekundy.
4. Czy po zamknięciu programu ustawienia czasu pracy i przerwy powinny być zapamiętane.

## Porównanie z siedmioma zasadami minutnika

Po spojrzeniu do lekcji udało się odtworzyć sześć z siedmiu zasad: regulowany czas pracy i przerwy, wspólny przycisk Start/Pauza, przycisk Reset, widoczny licznik cykli, automatyczne rozpoczęcie przerwy i format czasu mm:ss. W oryginalnym siódmym punkcie łączyły się zasady dotyczące języka interfejsu i sposobu zbudowania projektu; częściowo udało się odtworzyć język oraz brak dodatkowych bibliotek, ale nie dało się precyzyjnie odtworzyć całego językowego i technicznego wymagania z pamięci.

Program w sytuacji, o której żadna z siedmiu zasad nie mówiła, zachowuje liczniki i historię przy naciśnięciu Reset: reset nie zeruje `_cycles` ani `_history`, zatrzymuje timer i zawsze wraca do trybu pracy z ustawionym czasem pracy. To decyzja modelu, ponieważ nie wynikała z oryginalnego promptu ani z kodu wymagającego tego zachowania.
