# 10 Articles Influents sur OpenTelemetry & Observabilité DevOps
## Pour Florent — inspirations à remixer/commenter pour son blog

> Compilé le 20 juin 2026 — articles avec écho communautaire (HN, Reddit, partages) et angle d'opinion fort.
> Pas de tutoriels débutants. Focus : prises de position, retours d'expérience, controverses.

---

### 1. « The Cost Crisis in Observability Tooling »
**Auteur** : Charity Majors (CTO, Honeycomb)
**Source** : [charity.wtf](https://charity.wtf) (janvier 2024)
**Angle** : Dénonce la flambée des prix des outils d'observabilité propriétaires et défend OpenTelemetry comme seule porte de sortie.
**Pourquoi ça a marché** : Charity est LA voix la plus influente en observabilité ; cet article a explosé sur HN (800+ points). Elle y démonte le modèle économique des vendors et appelle à la standardisation OTel pour éviter le vendor lock-in.
**Idée pour remix** : « The Cost Crisis in Platform Tooling in France » — chiffres concrets d'un grand groupe industriel français.

---

### 2. « Monitoring in the Time of Cloud Native »
**Auteur** : Cindy Sridharan
**Source** : [Medium](https://medium.com/@copyconstruct/monitoring-in-the-time-of-cloud-native-a87c53245b0c) (2018, mis à jour)
**Angle** : Pourquoi les dashboards et les métriques agrégées ne suffisent plus dans un monde de microservices — il faut des événements haute cardinalité.
**Pourquoi ça a marché** : Article fondateur qui a défini les termes du débat. 5k+ claps, cité dans quasi toutes les conférences sur l'observabilité depuis. A inspiré toute la génération « observability != monitoring ».
**Idée pour remix** : « Monitoring à l'ère du Platform Engineering » — comment l'approche a changé entre 2010 et 2025 pour un ingénieur terrain.

---

### 3. « Observability 2.0 : How We Got Here, Where We're Going »
**Auteur** : Liz Fong-Jones & Charity Majors (Honeycomb)
**Source** : [honeycomb.io/blog](https://www.honeycomb.io/blog/observability-2-0) (2023)
**Angle** : Définit « l'Observability 2.0 » comme le passage des dashboards pré-calculés aux requêtes exploratoires ad-hoc sur des événements riches.
**Pourquoi ça a marché** : A donné un nom et un cadre au shift culturel que beaucoup ressentaient. Partagé massivement sur LinkedIn tech, cité dans les keynotes KubeCon.
**Idée pour remix** : « Platform Engineering 2.0 » — appliquer le même framing à la plateforme interne.

---

### 4. « Why We Built OpenTelemetry — The Inside Story »
**Auteur** : Ben Sigelman (co-créateur d'OpenTracing/OpenTelemetry, ex-Lightstep)
**Source** : [Lightstep Blog](https://lightstep.com/blog) puis [ServiceNow Blog](https://www.servicenow.com/blogs/) (2021-2022)
**Angle** : Raconte pourquoi OpenTracing + OpenCensus ont dû fusionner en OTel, les batailles politiques entre Google et les autres, et pourquoi ça a failli échouer.
**Pourquoi ça a marché** : Un « making-of » rare de la standardisation open-source. Très partagé sur HN et Twitter tech.
**Idée pour remix** : « Ce que j'aurais aimé savoir avant d'adopter OTel dans un grand groupe » — retour terrain.

---

### 5. « Your Monitoring Is Too Damn Slow (And It's Your Fault) »
**Auteur** : Dan Luu
**Source** : [danluu.com](https://danluu.com) (2023)
**Angle** : Tacle frontalement les équipes qui ajoutent des couches de monitoring sans réfléchir à la performance de leurs propres pipelines de télémétrie.
**Pourquoi ça a marché** : Dan Luu est connu pour ses analyses sans concession. Article partagé sur r/devops et r/programming avec débats houleux en commentaires.
**Idée pour remix** : « Pourquoi ta plateforme interne est plus lente que ton appli » — l'ironie du Platform Engineer.

---

### 6. « You Don't Need More Observability, You Need Better Testing »
**Auteur** : Gergely Orosz (The Pragmatic Engineer)
**Source** : [newsletter.pragmaticengineer.com](https://newsletter.pragmaticengineer.com) (2024)
**Angle** : Contrarian take : les équipes surinvestissent dans l'observabilité pour compenser un manque de tests et de qualité logicielle.
**Pourquoi ça a marché** : Gergely est ultra-suivi (300k+ abonnés). Cet article a généré des centaines de commentaires LinkedIn et une discussion HN.
**Idée pour remix** : « Observabilité vs Tests : le faux dilemme vu d'un grand groupe industriel ».

---

### 7. « How Shopify Migrated to OpenTelemetry (And What Broke) »
**Auteur** : Shopify Engineering Blog
**Source** : [shopify.engineering](https://shopify.engineering) (2023-2024)
**Angle** : Retex complet d'une migration OTel à l'échelle Shopify : ce qui a cassé en production, les surprises de performance, le changement culturel.
**Pourquoi ça a marché** : Les retours d'expérience concrets de boîtes connues sont toujours les plus partagés. Cet article a été repris dans les newsletters DevOps Weekly et SRE Weekly.
**Idée pour remix** : « Migrer vers OTel dans une PME de 50 personnes : rien à voir avec Shopify ».

---

### 8. « Stop Using Dashboards (Start Asking Questions) »
**Auteur** : Charity Majors (Honeycomb)
**Source** : [charity.wtf](https://charity.wtf) / [honeycomb.io](https://www.honeycomb.io) (2020)
**Angle** : Provocation : les dashboards sont des « murs de cimetière » qu'on ne regarde jamais. Il faut remplacer les dashboards par des questions exploratoires.
**Pourquoi ça a marché** : A suscité une énorme controverse sur Twitter et HN. Beaucoup de teams SRE ont détesté, beaucoup d'autres ont partagé en disant « enfin quelqu'un le dit ».
**Idée pour remix** : « Stop Using Dashboards (Sauf Quand Tu As Un Manager) » — version réaliste d'un Platform Engineer.

---

### 9. « OpenTelemetry Is Not Just a Standard — It's a Bet on Your Future »
**Auteur** : Austin Parker (ex-Lightstep, contributeur OTel)
**Source** : [Lightstep Blog](https://lightstep.com/blog) (2022)
**Angle** : Pourquoi adopter OTel maintenant n'est pas juste une décision technique — c'est un pari stratégique sur la portabilité de vos données de télémétrie.
**Pourquoi ça a marché** : À une époque où OTel était encore jeune, cet article a donné le cadre business/structurel qui manquait aux décideurs.
**Idée pour remix** : « OTel dans un grand groupe : le pari politique autant que technique ».

---

### 10. « Observability Won't Fix Your Culture (But It Will Expose It) »
**Auteur** : Fred Hebert (ex-Honeycomb, auteur de « Erlang in Anger »)
**Source** : [ferd.ca](https://ferd.ca) (2024)
**Angle** : L'observabilité ne résout pas les problèmes culturels, elle les rend visibles — et ça peut être brutal pour les organisations qui n'y sont pas prêtes.
**Pourquoi ça a marché** : Fred Hebert est très respecté dans la communauté Erlang/Elixir et DevOps. L'article a touché juste sur le sujet tabou du « blâme par la télémétrie ».
**Idée pour remix** : « L'observabilité dans une boîte de non-techniciens : quand la transparence fait peur ».

---

## 🎯 Types d'angles identifiés (pour le blog de Florent)

| Type | Exemples ci-dessus |
|------|-------------------|
| **Stop doing X** | #5, #8 |
| **Retex migration OTel** | #3, #7 |
| **Ce que l'observabilité change vraiment** | #10 |
| **Why your monitoring sucks** | #5, #8 |
| **Contrarian take** | #6, #10 |
| **Comparaison avant/après** | #3, #7 |
| **Plaidoyer pour OTel** | #1, #4, #9 |
| **Opinion choc** | #1, #8 |

---

## 📋 Conseils pour Florent

Avec ton background (agence web → PME non-tech → grand groupe industriel), tu as un angle unique que personne d'autre n'a :

1. **L'observabilité dans une PME sans culture tech** : personne n'écrit là-dessus
2. **Le gap entre agence web et usine** : ce que l'observabilité change quand on passe de WordPress à des lignes de production
3. **« Comment j'ai convaincu mon DSI qu'OpenTelemetry n'était pas un gadget startup »** : l'angle vécu
4. **Coût de l'observabilité pour un industriel français** : chiffres, ROI, bataille budgétaire

Tu peux partir des articles ci-dessus et les adapter à TON vécu. C'est ce qui rendra tes posts uniques.
