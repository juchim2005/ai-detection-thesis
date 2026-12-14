# Pomysły na później

Pomysły, które pojawiły się w trakcie pracy, ale nie są potrzebne od razu.
Przy każdym: skąd się wziął i na kiedy.

---

## 1. Model na surowych danych vs model na wyczyszczonych

Wytrenować ten sam model dwa razy: na surowych tekstach (z artefaktami) i na wyczyszczonych.
Różnica w wynikach pokaże, ile „skuteczności” pochodzi z artefaktów (gwiazdki markdown,
typograficzne apostrofy, brak spacji po kropce, {{USERNAME}} itd.), a nie ze stylu.
SHAP pokaże, na których cechach opiera się każdy z modeli.

- Skąd: EDA, sekcja 8 (artefakty)
- Na kiedy: styczeń (razem z SHAP)
- Wymaga: kolumna `text_raw` (jest w `text_cleaned.parquet`)

## 2. Jak detektor traktuje teksty ludzkie poprawione przez AI (`ai_edited`)

Główny model uczy się na `human_written` vs `ai_generated`. Potem sprawdzić, co mówi o tekstach
`ai_edited`. Można porównać wynik z `cosine_score` (jak mocno tekst został zmieniony).

- Skąd: opis zbioru ai-detection-demo
- Na kiedy: styczeń

## 3. Rozpoznawanie rodziny modelu (Claude / GPT / Gemini)

Klasyfikacja wieloklasowa na tekstach `ai_generated` (ok. 9 500 tekstów na model).

- Skąd: rozmowa o wyborze zbioru
- Na kiedy: opcjonalnie, jeśli starczy czasu

## 4. Test na najnowszych modelach

Wygenerować małą własną próbkę testową (100–200 tekstów) aktualnymi modelami i sprawdzić,
czy detektor sobie z nimi radzi. Pokazuje problem starzenia się detektorów.

- Skąd: rozmowa o tym, że każdy zbiór danych się starzeje
- Na kiedy: styczeń

## 5. Test odporności – usunięcie pauz

Zamienić w tekstach AI pauzy (—, –) na przecinki i sprawdzić, jak spada skuteczność.
Pokazuje, jak bardzo model zależy od jednej cechy. Rozwinięcie testu z poprzedniego semestru.

- Skąd: EDA, sekcja 8 – pauzę ma 41% tekstów `ai_generated` i tylko 8% ludzkich
- Na kiedy: styczeń

## 6. Drugi zbiór jako test na innych modelach

`pangram/editlens_iclr` (gpt-4.1, claude-sonnet-4, gemini-2.5-flash, Llama 3.3).
Zbiór zamknięty, trzeba poprosić o dostęp.

- Skąd: lista źródeł (G-reen/model-family-step1-train)
- Na kiedy: opcjonalnie

## 7. Cechy oparte na prawdopodobieństwie słów (perplexity) – NAJWAŻNIEJSZE

W literaturze „artefakty statystyczne” tekstu AI to przede wszystkim statystyki prawdopodobieństwa
słów według małego modelu językowego (np. GPT-2): perplexity, rozkład rang słów (metoda GLTR),
zmienność perplexity między zdaniami. Teksty AI składają się ze słów bardziej „przewidywalnych”.
Bez tego praca opiera się tylko na prostej stylometrii, a tytuł mówi o artefaktach statystycznych.

- Skąd: przegląd notebooka 03 pod kątem zgodności z tytułem pracy
- Na kiedy: styczeń
- Wymaga: torch + transformers, GPT-2 na CPU; prawdopodobnie na próbce (np. 20 tys. tekstów),
  bo na całym zbiorze liczenie trwałoby kilka godzin

## 8. Model bazowy TF-IDF do porównania

Regresja logistyczna na TF-IDF (bag of words). Nieinterpretowalny, ale mocny punkt odniesienia:
pokaże, ile tracimy, używając tylko interpretowalnych cech stylometrycznych.

- Na kiedy: notebook 04 (jeśli starczy czasu) albo styczeń

## 9. Dodatkowe proste cechy stylu

- odsetek skrótów typu don't, I'm (apostrof w środku słowa)
- odsetek zaimków pierwszej osoby (I, me, my)
- odsetek słów funkcyjnych (the, of, and, ...)
- czytelność (Flesch Reading Ease, biblioteka textstat)

- Na kiedy: opcjonalnie, styczeń

## 10. Lepszy podział na zdania

Obecny podział po „. ! ?” myli się przy skrótach (Mr., U.S., e.g.). Można użyć `nltk.sent_tokenize`
albo spaCy i sprawdzić, czy wyniki się zmieniają.

- Na kiedy: opcjonalnie (na razie opisane jako ograniczenie)

## 11. Skuteczność pojedynczych cech (ROC AUC jednej cechy)

Dla każdej cechy osobno: jak dobrze sama odróżnia klasy. Bardziej czytelne niż korelacja Pearsona
dla cech o skośnych rozkładach.

- Na kiedy: notebook 04 albo styczeń

## 12. PCA jako wizualizacja

Rzut cech na 2 wymiary i wykres human vs AI. Do modelowania niepotrzebne (żadna para cech
nie ma korelacji powyżej 0,7), ale może być dobrym rysunkiem w pracy.

- Na kiedy: opcjonalnie

## 13. Cyfry i wielkie litery – styl czy sposób generowania?

Teksty `ai_generated` mają mniej cyfr i wielkich liter. Część różnicy może wynikać z tego,
że model nie widział oryginału (tylko temat), więc nie znał konkretnych liczb i nazw.
Do sprawdzenia: porównać z `ai_edited` (tam model widział tekst) i opisać jako zagrożenie trafności.

- Skąd: notebook 03, sekcja 4
- Na kiedy: opis w pracy (rozdział o cechach)

## 14. Schematyczne początki tekstów AI

Teksty `ai_generated` często zaczynają się tak samo („I really wanted to love this place”).
Można zmierzyć, jak bardzo powtarzalne są początki w każdej klasie.

- Skąd: EDA, sekcja 8 (początki tekstów)
- Na kiedy: opis w pracy albo dodatkowa cecha

## 15. Akapity jako cecha – tylko dla części źródeł

W recenzjach i tweetach ludzkie teksty straciły znaki nowej linii przy tworzeniu oryginalnych
zbiorów. Cechy związane z akapitami miałyby sens tylko dla fineweb_edu i reddit_writing_prompts.

- Na kiedy: opcjonalnie

---

## Zrobione

- Profil interpunkcji jako cechy – notebook 03 (wynik: ludzie używają nawiasów częściej niż AI).

## Do opisania w pracy

- Akapit o odrzuconym zbiorze AI Text Detection Pile: stare modele (GPT-2/3, GPT-J, ChatGPT 2022),
  artefakty różne dla klas, opis zbioru niezgodny z danymi.
- Ograniczenie: każdy publiczny zbiór danych jest 1–2 lata za najnowszymi modelami.
