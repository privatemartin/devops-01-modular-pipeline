# Cvičení 1 — Modularizace pipeline

> **Jazyky:** Primární text je v angličtině v [README.md](./README.md). Tento soubor je česká varianta.

## K čemu cvičení slouží

Rozdělíš monolitický `azure-pipelines.yml` na **šablony** v `templates/`, použiješ **`extends`** a **parametry**, aby šel build/deploy znovu použít.

## Veřejný repozitář

Do Gitu nedávej secrets, interní URL ani názvy skutečných service connections. V příkladech používej zástupné hodnoty.

## Větve repozitáře

Až bude cvičení v samostatném Git repozitáři:

- **`main`** — Větev, kterou si máš **naklonovat** (výchozí). Je v ní **jen zadání a případné výchozí soubory**, **bez hotového řešení** — úlohu plníš sám podle README.
- **`result`** — Volitelná větev s **referenčním řešením**, které bude **průběžně doplňované** commity. Po vlastním pokusu si můžeš stáhnout řešení nebo se s ním porovnat: `git fetch origin result` a `git checkout result`.

## Předpoklady

- Azure DevOps projekt s YAML pipeline z repozitáře
- Existující pipeline nebo minimální ukázková aplikace k refaktoringu

## Jak pracovat se složkou

1. Složka je **kořen nového Git repozitáře**.
2. `azure-pipelines.yml` **extenduje** šablony.
3. `templates/build.yml` a `templates/deploy.yml` obsahují logiku.

## Splnění (checklist)

- `extends` na šablony, build v `templates/build.yml`, deploy v `templates/deploy.yml`.
- Stejné chování jako před refaktoringem.
- **Bonus:** parametry pro dev / test / prod.

## Tipy

- Parametry typuj podle dokumentace Azure Pipelines.

