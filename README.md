[Hellowork Jobs Scraper](https://apify.com/sbzh/hellowork-jobs-scraper?fpr=data)

![Exploitez les offres d'emploi Hellowork dans votre projets](https://images.apifyusercontent.com/J5hiuL3veRxe_W9ZOIHh-mKMFSgSnTq82mdk6KnAE9M/w:1800/cb:1/aHR0cHM6Ly9pLmltZ2hpcHBvLmNvbS9maWxlcy95T29WNzQxNmNNLnBuZw.webp)

# HelloWork Jobs Scraper

## Pourquoi scraper les offres d'emploi sur HelloWork ?

HelloWork est le premier acteur digital français de l’emploi, du recrutement et de la formation. La plateforme référence plus de **800 000 offres d'emploi** en France et permet aux entreprises, cabinets de recrutement et centres de formation de diffuser leurs opportunités.

Avec ce scraper, vous pouvez exploiter ces données publiques pour :

- **Analyser le marché de l'emploi** : Suivre les tendances de recrutement et les besoins émergents.
- **Automatiser la veille RH** : Récupérer en temps réel les offres correspondant à vos critères.
- **Surveiller les concurrents** : Identifier les entreprises qui recrutent et les postes ouverts.
- **Améliorer la recherche d'emploi** : Rassembler facilement les opportunités correspondant à un profil précis.

## Fonctionnalités du scraper

Ce scraper permet d'extraire jusqu'à **1 800 offres d'emploi par opération** en appliquant divers filtres avancés.

### Paramètres d'entrée

| Paramètre | Type | Description |
| --- | --- | --- |
| `sort_by` | String | Trier les offres par pertinence ou date |
| `keywords` | String | Mot-clé ou intitulé du poste recherché |
| `location` | String | Ville ou région ciblée |
| `distance` | String | Distance maximale des offres par rapport au lieu |
| `contract` | Array | Type(s) de contrat souhaité(s) (CDI, CDD, Stage, etc.) |
| `period` | String | Ancienneté des offres (24h, 3j, 7j, 30j) |
| `remote_policy` | Array | Politique de télétravail (Complet, Partiel, Aucun, etc.) |
| `company_type` | Array | Type d'entreprise (Entreprise, Cabinet de recrutement, etc.) |
| `limit` | Number | Nombre maximum d'offres d'emploi Hellowork souhaité |

### Données extraites

| Champ | Description | Exemple de valeur |
| --- | --- | --- |
| `job_id` | Identifiant unique de l'offre | `62810499` |
| `job_title` | Intitulé du poste | `Educateur H/F` |
| `company` | Nom de l'entreprise | `Association loi 1901` |
| `company_logo` | URL du logo de l'entreprise | `https://f.hellowork.com/img/entreprises/123456.png` |
| `company_id` | Identifiant de l'entreprise | `123456` |
| `company_link` | Lien vers l'entreprise | `https://www.hellowork.com/fr-fr/entreprises/association-loi-1901-123456.html` |
| `location` | Localisation de l'emploi | `Lyon - 69` |
| `city` | Ville | `Lyon - 69` |
| `department` | Département | `69` |
| `country` | Pays | `Belgique` *(cette valeur n'est pas systématiquement renseignée. Si vide, il est probable que l'offre soit en France)* |
| `contract` | Type de contrat | `CDI` |
| `employment_type` | Rythme de travail | `Temps partiel` |
| `salary` | Salaire proposé | `11,91 - 12,35 € / heure` |
| `time` | Ancienneté de la publication | `il y a 1 heure` |
| `link` | URL de l'offre | `https://www.hellowork.com/fr-fr/emplois/62810499.html` |
| `remote` | Rythme de télétravail | `Télétravail partiel` |
| `duration` | Durée du contrat | `18 mois` |
| `extraction_date` | Date d'extraction | `2025-03-10T22:30:53.799Z` |
| `longitude` | Longitude | `43.637733459472656` |
| `latitude` | Latitude | `7.132649898529053` |
| `description` | Description du poste *(peut contenir des balises HTML)* | `<h2>Présentation du poste</h2><p> ... </p>` |
| `list_tags` | Tags associés | `Bac +3, Bac +4, Services aux Personnes • Particuliers` |
| `is_recruiting_firm` | Offre d'emploi publiée par un cabinet de recrutement | `false` |
| `experiences` | Niveaux d'expérience requis | `Exp. 1 à 7 ans` |
| `educations` | Niveaux d'éducation requis | `Bac +3, Bac +4` |
| `industries` | Secteurs d'activité | `Services aux Personnes • Particuliers` |

## Tarification

Ce scraper fonctionne avec le modèle de tarification basé sur l'usage d'Apify. Avec le **plan gratuit**, vous pouvez tester l'outil durant 3 jours. Pour un usage régulier, le **Starter plan** de Apify permet de lancer des milliers d'extractions.

## Légalité et conformité

Ce scraper est **éthique et conforme aux réglementations**. Il ne collecte que des **données publiques** accessibles sur HelloWork. Aucune information personnelle ou confidentielle non publique (emails, numéros de téléphone) n'est extraite.

Cependant, certaines informations peuvent être considérées comme des données personnelles sous le RGPD et d'autres régulations locales. Assurez-vous d'utiliser ces données dans un cadre légal et éthique.

---

🚀 Essayez-le maintenant sur Apify et optimisez votre veille emploi !

---

## FAQ

### Nombre d'annonces supérieur à la Limit

**Quelles sont les données retournées ?**

Ce scraper Hellowork retourne l'ensemble des informations relatives aux offres d'emploi accessibles publiquement.

**Pourquoi le nombre d'annonces retournées peut être supérieur à la Limit renseignée en input ?**

Ce scraper Hellowork extrait les annonces par lot. Le nombre d'annonces Hellowork retournées peut être supérieur à la Limit renseignée en input car le lot d'annonces en cours d'extraction à débuté avant cette limite. L'intégralité du lot avec les annonces Hellowork va alors être retournée et le scraper s'arrêtera.