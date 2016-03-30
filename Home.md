Current Podio app: https://podio.com/aiesec-krakow-local-committee/2015-igcdp-aiesec-uni-delivery/apps/kursanci

New Podio app draft: https://podio.com/aiesec-krakow-local-committee/university-system


# Old description and plans:

Pełna automatyzacja:  
Postawić stronę na frameworku CakePHP  
Strona stoi na naszym serwerze i korzysta z bazy danych MySQL  
Baza danych jest aktualizowana przez webhooki PODIO  

Aplikacja działa według struktury drzewa  
-> Języki  
     -> zawierają Grupy  
          -> zawierają Kursantów  

Języki i grupy mają po dwie kategorie:  
Uruchomiona [enabled] (TAK/NIE) (ukryte zarówno w harmonogramie, na stronie głównej i w formularzu)  
Zapisy [opened/closed] (Aktywne/Wstrzymane) (w formularzu zaznaczone jako "brak miejsc"  

Każda grupa ma maksymalną ilość osób, po przekroczeniu której zapisy zostają automatycznie wstrzymane

Każda grupa może odbywać się do dwóch razy w tygodniu (pola dzień tygodnia1, godzina1, opis1 oraz to samo nr. 2). Pola są nieobowiązkowe (więc zajęcia indywidualne nie będą pokazywane w harmonogramie)

Harmonogram pobiera informacje z aplikacji Grupy


Każdy komitet ma swoją osobną bazę danych

Na bazie danych łatwiej włączać i wyłączać języki


### Tabele:

    ustawienia (zapisy uruchomione, wysokość zniżki itp.)
    Kursanci - zapisuje nowych kursantów też do bazy danych, dzięki temu można ograniczać liczbę miejsc w grupach
    Oferta językowa
    Grupy językowe (razem z indywidualnymi)


### Formularz automatyczny:

    Pobierz wszystkie JĘZYKI i wrzuć do tablicy
    Pobierz wszystkie POZIOMY i sprawdź do którego JĘZYKA są przypisane
    Pobierz wszystkie GRUPY i sprawdź do którego POZIOMU są przypisane
    Dla każdej GRUPY pobierz ilość przypisanych do niej KURSANTÓW
    Wyświetl JĘZYKI do wyboru
    Po wybraniu JĘZYKA pokaż POZIOMY przypisane do niego
    Po wybraniu POZIOMU pokaż GRUPY przypisane do niego
    Jeśli ilość KURSANTÓW w GRUPIE jest mniejsza niż max, pozwól się na nią zapisać


Aby pobrać itemy przypisane do innego itema, wykorzystać PodioItem::get_references( $item_id );

Sprawdź czy zapisy są uruchomione  
Jeśli zapisy są uruchomione, pobierz wszystkie aktywne języki i wyświetl je jako opcje do wybrania

Osobna aplikacja Oferta językowa do włączania i wyłączania języków oraz dodawania nowych w ofercie

Można zaznaczyć chęć zapisu na dwa języki (opcja "Chcę się zapisać na dwa języki ze zniżką") i wtedy formularz pojawi się ponownie

Całkowita kwota do zapłaty będzie się pojawiać już podczas wypełniania formularza.

Dodać miejsce na wpisanie kodu ze zniżką (dla aiesecerów)


Mailing po zapisie:  
System sprawdza (przez API Mandrilla) czy mail został otwarty (odbiera webhook) i ustawia Kursantowi "Otworzył mail po rejestracji" na TAK