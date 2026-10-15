Wiesz co? Ja myślę, że to jest bardzo dobry moment, żeby pomyśleć o automatyzacji, bo właśnie wykonaliśmy coś, co można potraktować jako **powtarzalny proces przygotowania środowiska pracy dla architekta, a następnie dewelopera AI**.

I moim zdaniem nie należy automatyzować tego jednym wielkim promptem. Lepiej rozbić cały proces na kilka etapów.

## 1. Co właściwie zrobiliśmy?

Z tego, co opisujesz, nasz proces wygląda tak:

1. **Kontrola punktu wyjścia**
   - Wszystko zakomitowane.
   - Brak niezapisanych zmian.

2. **Przygotowanie dokumentacji**
   - Poprawienie struktury dokumentów.
   - Usunięcie numeracji.
   - Folder oznacza feature.
   - Pliki oznaczają kolejne stany realizacji feature'a.

3. **Przygotowanie kontekstu projektu**
   - Główna roadmapa.
   - Główny cel projektu.
   - Aktualny stan projektu.
   - Następne zadanie.

4. **Przygotowanie nowego feature'a**
   - Opis feature'a.
   - Poprawienie ścieżek źródłowych.
   - Przygotowanie kontekstu dla architekta.

5. **Przygotowanie architekta**
   - Ustawienie odpowiedniej roli.
   - Przekazanie roadmapy.
   - Przekazanie opisu feature'a.
   - Wygenerowanie prompta wykonawczego.

6. **Gotowość do implementacji.**

To jest już całkiem dobrze zdefiniowany workflow.

## 2. Jak bym to zautomatyzował?

Zrobiłbym coś w rodzaju małego orkiestratora.

Na przykład:

```text
/project
    /roadmap
    /features
        /feature-a
        /feature-b
    /context
    /agents
        architect.md
        developer.md

    /automation
        config.json
        prepare-feature.ts
        validate-context.ts
        generate-prompt.ts
```

I teraz najważniejsze: **niech każdy etap będzie osobną operacją, którą można zweryfikować.**

### Etap A — Project Validator

Skrypt sprawdza:

- Czy repozytorium jest czyste?
- Czy wszystkie wymagane dokumenty istnieją?
- Czy ścieżki w dokumentacji są poprawne?
- Czy istnieją wymagane pliki kontekstowe?
- Czy struktura feature'a jest prawidłowa?
- Czy konfiguracja JSON jest poprawna?

Jeśli coś się nie zgadza, proces się zatrzymuje.

### Etap B — Context Builder

Na podstawie konfiguracji budujemy kontekst dla architekta.

Przykładowy JSON:

```json
{
  "feature": "player-animation",
  "project": {
    "roadmap": "docs/roadmap.md",
    "goal": "docs/project-goal.md",
    "currentState": "docs/current-state.md",
    "nextTask": "docs/next-task.md"
  },
  "featureContext": {
    "description": "features/player-animation/description.md"
  },
  "agents": {
    "architect": "agents/architect.md"
  }
}
```

Nie wpisujemy wszystkiego ręcznie do prompta.

Skrypt odczytuje te dokumenty, sprawdza ich dostępność i przygotowuje odpowiedni kontekst.

### Etap C — Architect

Tutaj mamy już gotowy kontekst.

Uruchamiamy architekta, który:

- Analizuje roadmapę.
- Analizuje aktualny stan projektu.
- Analizuje opis feature'a.
- Przygotowuje rozwiązanie.
- Generuje prompt dla dewelopera.

Ważne: architekt nie powinien samodzielnie zakładać, że dokumentacja jest kompletna. Powinien mieć możliwość zgłoszenia braków.

### Etap D — Developer

Dopiero po zaakceptowaniu wyniku architekta uruchamiamy dewelopera.

I tutaj widzę bardzo ważny element: **bramka akceptacyjna pomiędzy architektem a deweloperem.**

Nie chciałbym, żeby automatyzacja bezwarunkowo przekazywała każdy wygenerowany plan do implementacji.

---

## 3. Czy potrzebujemy do tego Codexa albo Claude'a?

Moim zdaniem tak, ale nie do wszystkiego.

Podzieliłbym odpowiedzialność następująco:

| Zadanie                      | Narzędzie        |
| ---------------------------- | ---------------- |
| Sprawdzanie struktury plików | TypeScript       |
| Walidacja JSON               | TypeScript / Zod |
| Sprawdzanie ścieżek          | TypeScript       |
| Kontrola Git                 | Git CLI          |
| Budowanie kontekstu          | TypeScript       |
| Analiza architektoniczna     | AI Architect     |
| Generowanie prompta          | AI Architect     |
| Implementacja                | Codex            |
| Walidacja implementacji      | Skrypty + AI     |

Dlaczego tak?

Bo nie chcemy, żeby AI sprawdzało rzeczy, które można sprawdzić deterministycznie.

Jeżeli plik nie istnieje, to nie potrzebujemy do tego modelu językowego.

Jeżeli JSON jest niepoprawny, również nie potrzebujemy AI.

AI powinno zajmować się tym, co rzeczywiście wymaga rozumowania.

---

## 4. Jest jeszcze jedna rzecz, którą bym rozważył

Zamiast budować automatyzację wokół promptów, zbudowałbym ją wokół **stanów procesu**.

Przykładowo:

```text
IDLE
  |
  v
PROJECT_VALIDATED
  |
  v
CONTEXT_PREPARED
  |
  v
ARCHITECT_READY
  |
  v
ARCHITECTURE_GENERATED
  |
  v
ARCHITECTURE_APPROVED
  |
  v
DEVELOPER_READY
  |
  v
IMPLEMENTATION
  |
  v
VALIDATION
  |
  v
COMPLETED
```

Każdy stan oznacza, że określone warunki zostały spełnione.

Dzięki temu:

- Możemy wznowić proces od ostatniego poprawnego stanu.
- Nie musimy za każdym razem powtarzać wszystkiego.
- Możemy automatycznie wykrywać, gdzie proces się zatrzymał.
- Możemy później dodawać kolejnych agentów.

## 5. Moja propozycja

Na początek nie budowałbym jeszcze wielkiego systemu agentowego.

Zrobiłbym jeden program TypeScript, który udostępniałby komendę:

```bash
npm run feature:prepare -- player-animation
```

Program:

1. Sprawdza Git.
2. Waliduje strukturę projektu.
3. Waliduje dokumentację.
4. Sprawdza konfigurację kontekstu.
5. Przygotowuje kontekst architekta.
6. Generuje prompt.
7. Zapisuje wynik w odpowiednim miejscu.
8. Informuje, czy można rozpocząć pracę architekta.

Na tym etapie jeszcze nie musi nawet wywoływać AI.

Później dodajemy integrację z API lub CLI wybranego agenta.

---

### I najważniejsza myśl

Myślę, że nie budujemy tutaj po prostu automatyzacji generowania promptów.

Budujemy **pipeline realizacji feature'ów z wykorzystaniem agentów AI**.

To jest trochę inna perspektywa i moim zdaniem znacznie ciekawsza.

Prompt jest tylko jednym z produktów tego procesu. Prawdziwą wartością jest to, że mamy kontrolowany, powtarzalny sposób przechodzenia od pomysłu na feature do gotowej implementacji.

I właśnie od takiego małego orkiestratora TypeScript bym zaczął.
