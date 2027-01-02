# Cybersécurité & développement

EPITA Bachelor Cybersécurité (S1) · en recherche d'alternance cyber

## Projets

- **[blood-ecosystem-audit](https://github.com/Fusioner45/blood-ecosystem-audit)** — audit indépendant de l'écosystème Blood : les **99 packages first-party** (v0.0.30) résumés et limités un par un, et les **besoins non couverts prouvés** (méthode : catalogue + lecture des README + sondes) — c'est cette méthode qui a guidé la création de `ini` et `fr-number`
- **[ini](https://github.com/Fusioner45/ini)** — package Blood publié : lecture des fichiers INI (`[section]`, `cle = valeur`) avec la sémantique exacte du configparser de Python, **vérifiée par test différentiel (600 fichiers, 0 écart)** · 23 tests + fuzz · scanné blood-scanner 100/A · **listé dans [Awesome Blood](https://github.com/hashgraph-online/awesome-blood)**
- **[fr-number](https://github.com/Fusioner45/fr-number)** — package Blood publié ([`blood pkg add github:Fusioner45/fr-number@v0.1.1`](https://github.com/anomalyco/blood/blob/main/docs/guide/packages.md)) : nombres et prix écrits à la française (insécables U+202F/U+00A0, virgule décimale, milliers) · 17 tests dont 2 property · CI épinglée sur la release avec SHA-256 vérifié + job scan · consommé par deal-checker · **listé dans [Awesome Blood](https://github.com/hashgraph-online/awesome-blood)**
- **[deal-checker](https://github.com/Fusioner45/deal-checker)** — port d'un script de veille bash en [Blood](https://github.com/anomalyco/blood) (langage agent-first pre-alpha) : parseur de markdown eBay FR, règle de décision, CLI natif · 24 tests dont 4 property-based (fuzz) · CI GitHub Actions (check / test / fuzz / scan) · a migré vers Blood 0.0.30 le jour de sa sortie (le chemin de migration officiel `blood rewrite` n'existe pas sur Windows — bump manuel prouvé par `blood check --all-errors` et la CI) · consomme le package fr_number
- **Contributeur [hashgraph-online/blood-scanner](https://github.com/hashgraph-online/blood-scanner)** — règle supply-chain `CREDENTIAL_FILE_COMMITTED` **mergée** ([#119](https://github.com/hashgraph-online/blood-scanner/pull/119), ruleset 2.9.0) : détection de credentials commités (`.npmrc`, `.netrc`, `.git-credentials`) · rapport de build Windows natif ([#117](https://github.com/hashgraph-online/blood-scanner/issues/117), fermé par la doc du README) · crédité dans les notes de version [v0.19.0](https://github.com/hashgraph-online/blood-scanner/blob/main/docs/releases/v0.19.0.md)
- **Contributeur [anomalyco/blood](https://github.com/anomalyco/blood)** (30k★) — bug compiler/toolchain Windows root-causé avec repro minimal ([#13756](https://github.com/anomalyco/blood/issues/13756)), données de confirmation sur le trim Unicode ([#376](https://github.com/anomalyco/blood/issues/376)) et le skill agent ([#3980](https://github.com/anomalyco/blood/issues/3980))

## Pratiqué

Audit supply chain (blood-scanner, SARIF) · tests property-based · fuzzing avec shrinking · analyse toolchain clang / lld-link / MSVC · GitHub Actions avec pins SHA · rapports de bug reproductibles · cycle de review de PR (rebase, review bot, réponse point par point) · publication et consommation de packages tiers (.Git deps, lockfile, tags)

## En cours

- PR [#123](https://github.com/hashgraph-online/blood-scanner/pull/123) sur blood-scanner : extension de `CREDENTIAL_FILE_COMMITTED` à `.pypirc` et `.docker/config.json` (ruleset 2.10.0), précédée d'une matrice de couverture mesurée · suivi des issues upstream (#13756 / #376 / #117 / #3980)
