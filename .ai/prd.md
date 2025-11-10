# Dokument wymagań produktu (PRD) - AI Flashcard Generator

## 1. Przegląd produktu

AI Flashcard Generator to aplikacja internetowa zaprojektowana w celu usprawnienia procesu nauki poprzez automatyzację tworzenia fiszek edukacyjnych. Aplikacja wykorzystuje modele LLM (poprzez API) do generowania sugestii wysokiej jakości fiszek z tekstu dostarczonego przez użytkownika. Użytkownicy mogą również tworzyć, edytować i organizować fiszki manualnie. Głównym celem produktu jest zaoszczędzenie czasu studentów i profesjonalistów oraz ułatwienie im korzystania z efektywnej metody nauki, jaką są powtarzanie w odstępach (spaced repetition), poprzez zminimalizowanie wysiłku związanego z przygotowaniem materiałów.

## 2. Problem użytkownika

Głównym problemem, który rozwiązuje nasza aplikacja, jest czasochłonność i trudność manualnego tworzenia fiszek. Użytkownicy, zwłaszcza ci nowi w metodzie fiszek, często borykają się z dwoma wyzwaniami:
1.  Poświęcają znaczną ilość czasu na przepisywanie i formatowanie notatek w formie pytań i odpowiedzi.
2.  Mają trudności z optymalnym podziałem informacji, co prowadzi do tworzenia nieefektywnych fiszek – zbyt ogólnych lub zbyt szczegółowych.

## 3. Wymagania funkcjonalne

### 3.1. System kont użytkowników
-   Użytkownicy mogą zakładać konto za pomocą adresu e-mail i hasła.
-   Użytkownicy mogą logować się na swoje konto.
-   Dane użytkownika, w tym fiszki i grupy, są bezpiecznie przechowywane.

### 3.2. Generowanie fiszek przez AI
-   Użytkownik może wkleić tekst (od 1000 do 10000 znaków) w dedykowane pole tekstowe.
-   Aplikacja używa modelu GPT do analizy tekstu i generowania propozycji fiszek (kandydatów).
-   Każda fiszka składa się z "przodu" (pytanie, do 200 znaków) i "tyłu" (odpowiedź, do 500 znaków).
-   Zarówno tekst wejściowy, jak i wygenerowane fiszki podlegają walidacji na poziomie frontendu, backendu i bazy danych.

### 3.3. Proces recenzji wygenerowanych fiszek
-   Po wygenerowaniu, użytkownik jest przenoszony do interfejsu recenzji, gdzie widzi listę fiszek-kandydatów.
-   Dla każdej propozycji użytkownik ma trzy opcje: zaakceptuj, edytuj lub odrzuć.
-   Dostępna jest opcja masowej akcji "Zaakceptuj wszystkie".
-   Proces odbywa się synchronicznie. Tylko zaakceptowane (lub zaakceptowane i edytowane) fiszki są zapisywane w bazie danych.

### 3.4. Zarządzanie fiszkami
-   Użytkownicy mogą manualnie tworzyć fiszki za pomocą prostego formularza (przód i tył).
-   Użytkownicy mogą edytować istniejące, zapisane fiszki.
-   Użytkownicy mogą usuwać pojedyncze fiszki.

### 3.5. Organizacja fiszek
-   Użytkownicy mogą tworzyć "grupy" (talie) do kategoryzowania fiszek.
-   Po zaakceptowaniu fiszek z procesu recenzji, system prosi użytkownika o przypisanie ich do istniejącej grupy lub utworzenie nowej.

### 3.6. System nauki (Archiwizacja)
-   Użytkownik może oznaczyć fiszkę jako "zapamiętaną".
-   "Zapamiętane" fiszki są przenoszone do osobnego archiwum, oddzielając je od aktywnych kart do nauki.
-   Użytkownik ma możliwość ręcznego przywrócenia zarchiwizowanej fiszki z powrotem do aktywnej grupy.

### 3.7. Doświadczenie użytkownika (UX)
-   Po pierwszym zalogowaniu użytkownikowi wyświetlana jest prosta instrukcja obsługi aplikacji.
-   Po pomyślnym zapisaniu nowo wygenerowanych fiszek, użytkownik jest automatycznie przenoszony do widoku tych fiszek w ich grupie.

## 4. Granice produktu

### 4.1. Co wchodzi w zakres MVP
-   Generowanie fiszek z wklejonego tekstu.
-   Manualne tworzenie, edycja i usuwanie fiszek.
-   Prosty system kont (e-mail/hasło).
-   Organizacja fiszek w grupy.
-   Prosty mechanizm nauki oparty na archiwizacji.

### 4.2. Co NIE wchodzi w zakres MVP
-   Zaawansowany algorytm powtórek w odstępach (np. SuperMemo, Anki).
-   Import plików w formatach PDF, DOCX, itp.
-   Współdzielenie i publiczne udostępnianie grup fiszek.
-   Integracje z zewnętrznymi platformami edukacyjnymi.
-   Dedykowane aplikacje mobilne (produkt będzie dostępny tylko jako aplikacja webowa).
-   Mechanizmy zbierania opinii od użytkowników w aplikacji.

### 4.3. Ryzyka i otwarte kwestie
-   Ryzyko finansowe: MVP nie będzie zawierało żadnych limitów użycia API GPT, co stwarza ryzyko niekontrolowanych kosztów. Ta decyzja jest świadoma i akceptowana.
-   Narzędzia analityczne: Zdefiniowano metryki sukcesu, ale nie wybrano konkretnych narzędzi do ich śledzenia. Wybór narzędzia analitycznego jest poza zakresem tego dokumentu.

## 5. Historyjki użytkowników

### Zarządzanie kontem

-   ID: US-001
-   Tytuł: Rejestracja nowego użytkownika
-   Opis: Jako nowy użytkownik, chcę móc utworzyć konto za pomocą mojego adresu e-mail i hasła, aby móc zapisywać swoje fiszki.
-   Kryteria akceptacji:
    -   Formularz rejestracji zawiera pola na e-mail i hasło (z potwierdzeniem).
    -   System waliduje poprawność formatu adresu e-mail.
    -   System wymaga, aby hasło miało określoną minimalną siłę.
    -   Po pomyślnej rejestracji jestem automatycznie zalogowany i przekierowany do głównego panelu.
    -   W przypadku błędu (np. zajęty e-mail) wyświetlany jest czytelny komunikat.

-   ID: US-002
-   Tytuł: Logowanie do systemu
-   Opis: Jako powracający użytkownik, chcę móc zalogować się na moje konto, aby uzyskać dostęp do moich fiszek.
-   Kryteria akceptacji:
    -   Formularz logowania zawiera pola na e-mail i hasło.
    -   Po poprawnym wprowadzeniu danych jestem zalogowany i przekierowany do ostatnio używanej grupy fiszek lub głównego panelu.
    -   W przypadku błędnych danych wyświetlany jest czytelny komunikat o niepoprawnym loginie lub haśle.

### Proces generowania fiszek

-   ID: US-003
-   Tytuł: Generowanie fiszek z tekstu
-   Opis: Jako student, chcę wkleić tekst z moich notatek (od 1000 do 10000 znaków) i zainicjować proces generowania fiszek przez AI, aby zaoszczędzić czas.
-   Kryteria akceptacji:
    -   Na stronie głównej znajduje się pole tekstowe do wklejania tekstu.
    -   System waliduje długość tekstu wejściowego i informuje mnie, jeśli jest on za krótki lub za długi.
    -   Po kliknięciu przycisku "Generuj" wyświetlana jest informacja o trwającym procesie.
    -   Po zakończeniu generowania jestem przekierowany na ekran recenzji fiszek-kandydatów.

-   ID: US-004
-   Tytuł: Recenzja i edycja wygenerowanych fiszek
-   Opis: Jako użytkownik, chcę przejrzeć listę fiszek-kandydatów, aby móc je zaakceptować, edytować lub odrzucić przed zapisaniem.
-   Kryteria akceptacji:
    -   Na ekranie recenzji widzę listę wygenerowanych par (przód/tył).
    -   Każda fiszka ma opcje: "Zaakceptuj", "Edytuj", "Odrzuć".
    -   Kliknięcie "Edytuj" pozwala na modyfikację tekstu na przodzie i tyle fiszki w miejscu.
    -   Odrzucone fiszki są usuwane z listy.
    -   Dostępny jest przycisk "Zaakceptuj wszystkie", który akceptuje wszystkie widoczne na liście fiszki.

-   ID: US-005
-   Tytuł: Zapisywanie zaakceptowanych fiszek do grupy
-   Opis: Jako użytkownik, po zakończeniu recenzji chcę zapisać wszystkie zaakceptowane fiszki w nowej lub istniejącej grupie, aby utrzymać porządek w materiałach.
-   Kryteria akceptacji:
    -   Po kliknięciu "Zapisz" pojawia się okno dialogowe.
    -   Mogę wybrać istniejącą grupę z listy rozwijanej lub wpisać nazwę nowej grupy.
    -   Po wybraniu grupy i potwierdzeniu, fiszki są zapisywane w bazie danych i przypisywane do tej grupy.
    -   Jestem automatycznie przekierowany do widoku nowo dodanych fiszek w wybranej grupie.

### Zarządzanie fiszkami i grupami

-   ID: US-006
-   Tytuł: Manualne tworzenie fiszki
-   Opis: Jako użytkownik, chcę móc ręcznie dodać pojedynczą fiszkę do wybranej grupy, aby uzupełnić materiał o kluczowe pojęcia, których AI mogło nie wychwycić.
-   Kryteria akceptacji:
    -   W widoku grupy znajduje się przycisk "Utwórz nową fiszkę".
    -   Po kliknięciu pojawia się formularz z polami "Przód" i "Tył".
    -   System waliduje długość tekstu w obu polach (przód: maks. 200, tył: maks. 500 znaków).
    -   Po zapisaniu nowa fiszka pojawia się na liście fiszek w bieżącej grupie.

-   ID: US-007
-   Tytuł: Edycja istniejącej fiszki
-   Opis: Jako użytkownik, chcę mieć możliwość edycji zapisanej fiszki, aby poprawić błędy lub przeformułować treść.
-   Kryteria akceptacji:
    -   Każda fiszka na liście ma opcję "Edytuj".
    -   Po kliknięciu "Edytuj", mogę modyfikować treść przodu i tyłu fiszki.
    -   Po zapisaniu zmian, zaktualizowana treść jest widoczna na liście.

-   ID: US-008
-   Tytuł: Usuwanie fiszki
-   Opis: Jako użytkownik, chcę móc trwale usunąć fiszkę, której już nie potrzebuję.
-   Kryteria akceptacji:
    -   Każda fiszka na liście ma opcję "Usuń".
    -   Przed usunięciem system prosi o potwierdzenie operacji.
    -   Po potwierdzeniu fiszka jest trwale usuwana z bazy danych.

-   ID: US-009
-   Tytuł: Tworzenie nowej grupy fiszek
-   Opis: Jako użytkownik, chcę móc tworzyć puste grupy fiszek, aby z góry zaplanować organizację moich materiałów do nauki.
-   Kryteria akceptacji:
    -   W głównym panelu dostępna jest opcja "Utwórz nową grupę".
    -   Po podaniu nazwy, nowa, pusta grupa pojawia się na liście moich grup.

### Proces nauki

-   ID: US-010
-   Tytuł: Archiwizacja "zapamiętanej" fiszki
-   Opis: Jako użytkownik, podczas nauki chcę oznaczyć fiszkę jako "zapamiętaną", aby przenieść ją do archiwum i skupić się na materiale, który wciąż wymaga powtórzeń.
-   Kryteria akceptacji:
    -   Każda aktywna fiszka ma przycisk/opcję "Zapamiętane".
    -   Po kliknięciu, fiszka znika z listy aktywnych fiszek w grupie i jest przenoszona do archiwum.

-   ID: US-011
-   Tytuł: Przeglądanie i przywracanie zarchiwizowanych fiszek
-   Opis: Jako użytkownik, chcę mieć dostęp do listy zarchiwizowanych fiszek i móc przywrócić wybraną z nich do aktywnej nauki.
-   Kryteria akceptacji:
    -   W interfejsie grupy lub w ustawieniach konta jest link do "Archiwum".
    -   W archiwum widzę listę wszystkich "zapamiętanych" fiszek.
    -   Każda zarchiwizowana fiszka ma opcję "Przywróć".
    -   Po kliknięciu "Przywróć", fiszka wraca na listę aktywnych kart w swojej oryginalnej grupie.

## 6. Metryki sukcesu

Kryteria sukcesu produktu będą mierzone za pomocą następujących kluczowych wskaźników wydajności (KPI):

### 6.1. Jakość generowania AI
-   Metryka: Stosunek liczby fiszek zaakceptowanych przez użytkownika do całkowitej liczby unikalnych fiszek poddanych recenzji (zaakceptowanych + odrzuconych).
-   Cel: 75%
-   Sposób mierzenia: System analityczny musi śledzić zdarzenia "akceptuj" i "odrzuć" dla każdej fiszki-kandydata w procesie recenzji. Dane będą agregowane w celu obliczenia ogólnego wskaźnika akceptacji.

### 6.2. Adopcja funkcji AI
-   Metryka: Procentowy udział fiszek stworzonych za pomocą generatora AI w całkowitej liczbie fiszek w systemie.
-   Cel: 75%
-   Sposób mierzenia: Każdy rekord fiszki w bazie danych musi zawierać atrybut określający metodę jej utworzenia (np. `source: 'ai'` lub `source: 'manual'`). Metryka będzie obliczana na podstawie regularnych zapytań do bazy danych.
