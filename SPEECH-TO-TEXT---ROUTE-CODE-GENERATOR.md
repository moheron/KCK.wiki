# SPEECH TO TEXT
### ROUTE CODE GENERATOR


**Opis programu**

Program umożliwia nagranie komendy głosowej oraz jej przetworzenia na tzw. Route Code. 


**Kolejność czynności**

 •	Nagranie komendy głosowej

 •	Konwersja pliku dźwiękowego WAV do  FLAC

             Channels       : 2
             Sample Rate    : 44100
             Precision      : 32-bit
             Sample Encoding: 32-bit Float


 •	Przetworzenie przez Google Speech V2

 •	Odebranie informacji zwrotnej w postaci JSON

 •	Parsowanie komendy w postaci tekstowej na Route Code (Java)

 •	Wygenerowanie pliku Route Code z kodem trasy dla UNITY


**Składnia komend**

         Weź karton z regału XXXXXX i przenieś na pole YYYYYY.

         Na pole YYYYYY połóż karton za regału XXXXXX.


**XXXXXX** = {_lewego, środkowego, prawego_}

**YYYYYY** = {_lewe, środkowe, prawe_}

**Autorzy**

_@ [Aleksander Bińczyk](https://github.com/moheron)_

_@ [Mateusz Kociszewski](https://github.com/Xaroun)_

_@ [Maciej Nowakowski](https://github.com/mickeyMike)_


**Zasoby wykorzystane w programie**

[Newtonsoft Json.NET ](http://www.newtonsoft.com/json)

[CUETools](http://www.cuetools.net/wiki/Main_Page)

[NAudi .NET ](http://naudio.codeplex.com/license)

[Google Speech API v2 ](https://github.com/gillesdemey/google-speech-v2)