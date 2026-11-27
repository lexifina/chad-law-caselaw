# Tchad : décisions de justice (privé)

Décisions de justice relatives au Tchad, une par fichier : `<juridiction>/<année>/<date>-<numéro>.md`. Un commit par
décision, daté à midi (Africa/Ndjamena) du jour de la décision ; trailers `Decided`, `Court`, `Source`, `Source-status`.

## Contenu actuel

- `ccja/` : arrêts de la Cour commune de justice et d'arbitrage (CCJA) de l'OHADA rendus sur des recours formés contre
  des décisions de juridictions du Tchad ;
- les autres dossiers : décisions de juridictions tchadiennes en droit OHADA, quand le jeu de données les donne.

Source : le jeu de données « OHADA CCJA Court Decisions Corpus » (Maathis-com, Hugging Face, CC-BY-4.0), compilé à
partir des arrêts publiés par la CCJA et de la base OHADATA (ohada.com). Copie secondaire : seul le texte de la décision
est repris ; les résumés du jeu de données, les sommaires d'OHADATA et les observations de doctrine sont omis.
Exclues : les affaires protégées (mineurs, infractions sexuelles, statut personnel et famille). Les lignes sans date
sont écartées.

Pas repris : la Cour suprême et le Conseil constitutionnel du Tchad ne publient pas de base de décisions en ligne
(le site du Conseil constitutionnel, conseilconstitutionnel.td, ne donne que des actualités).

## JURICAF : Cour suprême du Tchad

- `cour-supreme/` : arrêts de la Cour suprême du Tchad publiés par JURICAF (<https://juricaf.org>, base de l'AHJUCAF),
  texte pseudonymisé par la source. Licence de la base : ODbL 1.0 (<https://juricaf.org/static/licenceodbl>) ;
  attribution : JURICAF / AHJUCAF. Les affaires protégées (famille et statut personnel, successions, mineurs,
  infractions sexuelles) sont exclues.

## Revue juridique tchadienne (CEFOD)

- `cour-d-appel-de-ndjamena/`, `cour-supreme/` et autres : décisions de juridictions tchadiennes publiées par la Revue juridique tchadienne du CEFOD (2002-2007), d’après les copies de l’Internet Archive (le site cefod.org ne répond plus). Texte de la décision seul ; mots-clés, résumés et commentaires de la revue omis ; affaires protégées exclues.
