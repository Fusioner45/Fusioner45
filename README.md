# Cybersécurité & développement

EPITA Bachelor Cybersécurité (S1) · en recherche d'alternance cyber

## Projets

- **[deal-checker](https://github.com/Fusioner45/deal-checker)** — port d'un script de veille bash en [Blood](https://github.com/anomalyco/blood) (langage agent-first pre-alpha) : parseur de markdown eBay FR (insécables Unicode, virgule décimale), règle de décision, CLI natif · 23 tests dont 4 property-based (fuzz) · CI GitHub Actions (check / test / fuzz / scan) · blood-scanner **100/100** · validé sur données réelles
- **Contributeur [hashgraph-online/blood-scanner](https://github.com/hashgraph-online/blood-scanner)** — règle supply-chain `CREDENTIAL_FILE_COMMITTED` **mergée** ([#119](https://github.com/hashgraph-online/blood-scanner/pull/119), ruleset 2.9.0) : détection de credentials commités (`.npmrc`, `.netrc`, `.git-credentials`) · rapport de build Windows natif ([#117](https://github.com/hashgraph-online/blood-scanner/issues/117), fermé par la doc du README) · crédité dans les notes de version [v0.19.0](https://github.com/hashgraph-online/blood-scanner/blob/main/docs/releases/v0.19.0.md)
- **Contributeur [anomalyco/blood](https://github.com/anomalyco/blood)** (30k★) — bug compiler/toolchain Windows root-causé avec repro minimal ([#13756](https://github.com/anomalyco/blood/issues/13756)), données de confirmation sur le trim Unicode ([#376](https://github.com/anomalyco/blood/issues/376)) et le skill agent ([#3980](https://github.com/anomalyco/blood/issues/3980))

## Pratiqué

Audit supply chain (blood-scanner, SARIF) · tests property-based · fuzzing avec shrinking · analyse toolchain clang / lld-link / MSVC · GitHub Actions avec pins SHA · rapports de bug reproductibles · cycle de review de PR (rebase, review bot, réponse point par point)

## En cours

- PR [#123](https://github.com/hashgraph-online/blood-scanner/pull/123) sur blood-scanner : extension de `CREDENTIAL_FILE_COMMITTED` à `.pypirc` et `.docker/config.json` (ruleset 2.10.0), précédée d'une matrice de couverture mesurée · suivi des issues upstream (#13756 / #376 / #117 / #3980)
