# Klata — wyzwanie dnia 1,5 h

Aplikacja webowa na telefon (`index.html`), hostowana przez GitHub Pages:
https://fredtestujeai-hash.github.io/Klata/

- Codzienne wyzwanie na całe ciało: 15, 30, 45, 60 minut albo 1,5 godziny, do wyboru na ekranie Dziś razem ze sprzętem. Przerwy najwyżej 60 s.
- Podział czasu z kolejności priorytetów (klatka, brzuch, biceps, ramiona, plecy, dolna partia ciała), przeciąganych w Ustawieniach.
- Ćwiczenia w blokach według sprzętu: bez sprzętu, hantle 12,5 kg, hantle 6 kg, kettlebell 25 kg, guma. Najwyżej trzy rodzaje sprzętu dziennie.
- 143 ćwiczenia z animowanymi postaciami (w tym 59 z kanału YouTube FitCircuits), wymiana ćwiczenia na losowe inne na tę samą partię.
- Rozciąganie po treningu: 27 pozycji z kanału FitCircuits, 10 minut na każde 60 minut ćwiczeń, poza czasem treningu, dobrane do przećwiczonych mięśni; także po przerwanym treningu.
- Poziom każdego ćwiczenia: wszystkie serie na celu dają +1 poziom (co najmniej +1 powtórzenie lub +3 s na serię). Osobny poziom każdej partii i wspólna intensywność 1–10, która rośnie z postępem.
- Trening prowadzony seria po serii, zegar przerw, wcześniejsze zakończenie z zapisem.
- Rangi, odznaki, wykresy i historia liczone z zapisanych treningów.
- Dane: lokalnie w przeglądarce + synchronizacja do Supabase (tabela `klata_data`, jeden wiersz).
- Działa offline i instaluje się na ekranie głównym (manifest + service worker).

Pliki: `index.html` (cała aplikacja, konfiguracja Supabase w bloku `CLOUD`), `supabase.sql` (schemat),
`manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
