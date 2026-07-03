# temp_name
# Solutions récentes et réutilisables — anonymisation de logs

Complément au premier inventaire : ce document ne garde que les solutions **activement maintenues aujourd'hui** (2023-2026) ou dont l'algorithme reste directement réutilisable, en excluant les outils académiques abandonnés (TCPdpriv, CANINE, FLAIM, AnonTool...) déjà couverts précédemment. Nouveaux outils trouvés lors de cette recherche marqués **[NOUVEAU]**.

---

## A. Bibliothèques / moteurs de détection-anonymisation PII généralistes (texte libre → applicable aux logs)

### Microsoft Presidio
Déjà détaillé précédemment. Reste la référence la plus mature : NER (spaCy) + regex + logique contextuelle, opérateurs configurables (remplacement, masquage, hachage, chiffrement).

### **[NOUVEAU] Philterd toolkit (Phileas / Philter / PhEye)**
- **Nature :** bibliothèque Java/Python/.NET (Phileas) + API clé-en-main (Philter) + modèles NER dédiés (PhEye, basés sur GLiNER)
- **Technique :** détection hybride NLP + pattern matching, désambiguïsation contextuelle (ex. distingue un SSN d'un numéro de téléphone), validation par checksum pour les identifiants nationaux/financiers, remplacement par valeurs réalistes, **chiffrement préservant le format**, décalage de dates
- **Statut :** un des moteurs de redaction PII open source les plus anciens en maintenance continue (bibliothèque depuis 2017, toujours activement développée), déployable en un clic depuis les marketplaces AWS/GCP/Azure ou en conteneur auto-hébergé
- **Intérêt pour vous :** politique de redaction déclarative (langage PhiSQL) plutôt que du code — bon compromis si vous voulez de la configuration plutôt que de la programmation, avec un contrôle plus fin que Presidio sur la désambiguïsation.

### **[NOUVEAU] PII Guard**
- **Nature :** projet récent (2025), spécifiquement conçu pour l'anonymisation de **logs** (pas du texte générique)
- **Technique :** utilise un LLM local (gemma:3b via Ollama) plutôt que du regex/NER classique, pour détecter du PII même obfusqué, incomplet, multilingue ou noyé dans du texte non structuré ; couvre un large spectre incluant les catégories RGPD sensibles (origine ethnique, opinions politiques, données de santé, orientation sexuelle) en plus des identifiants classiques (IP, MAC, IMEI, device ID, cookie ID...)
- **Statut :** projet personnel, expérimental, "work in progress" — à ne pas déployer tel quel en production mais pertinent à citer dans votre état de l'art comme illustration de la tendance "LLM local pour anonymisation contextuelle de logs"
- **Intérêt pour vous :** démontre une approche différente (LLM local vs regex/NER) qui gère mieux les cas ambigus, au prix de la latence et d'un besoin de calcul (GPU/CPU pour l'inférence locale).

### **[NOUVEAU] Logging Redactor**
- **Nature :** petite bibliothèque Python (PyPI), mise à jour novembre 2025
- **Technique :** redaction basée sur des patterns regex et/ou des clés de dictionnaire (utile pour redacter directement des objets/dicts de log structurés, pas seulement du texte brut)
- **Intérêt pour vous :** taille et scope volontairement minimalistes — bon candidat "à lire le code source" plutôt qu'à intégrer tel quel, car il fait probablement ce que vous auriez écrit vous-même.

### **[NOUVEAU] log-sanitizer**
- **Nature :** CLI Python "local-first"
- **Technique :** s'appuie sur Presidio en interne, spécifiquement pensé pour retirer secrets et identifiants d'infrastructure de logs et fichiers de configuration avant partage
- **Intérêt pour vous :** wrapper pratique autour de Presidio orienté cas d'usage "log/config à partager avec un tiers" — proche de votre besoin de départ, à évaluer en priorité.

### **[NOUVEAU] redactomatic**
- **Nature :** outil Python multi-passes pour données conversationnelles (initialement transcriptions vocales et chat logs), format CSV
- **Technique :** passe SpaCy NER + passes regex complémentaires, remplacement par tag d'entité (`[PERSON]`) ou par valeur randomisée cohérente (même entité → même valeur de substitution dans toute la conversation), gestion de listes d'exclusion pour éviter les faux positifs
- **Intérêt pour vous :** pertinent si une partie de vos logs contient du texte conversationnel/support client plutôt que des logs techniques purs.

### **[NOUVEAU] OpenPipe/pii-redaction**
- **Nature :** package Python récent utilisant un LLM pour la détection PII
- **Technique :** trois modes — tag, redaction complète, ou remplacement par données synthétiques (via locale, ex. `en_US`), traitement par lot de fichiers JSONL
- **Intérêt pour vous :** pertinent si vos logs sont déjà structurés en JSONL et que vous voulez générer un jeu de données anonymisé exploitable pour de l'analyse, pas seulement pour de l'archivage.

### GLiNER (brique technique, pas un outil complet)
Modèle de NER léger de plus en plus utilisé comme alternative à spaCy dans les nouveaux outils (il sert de moteur à PhEye ci-dessus, entre autres). À mentionner dans la partie "techniques" de votre état de l'art comme évolution récente des modèles de détection sous-jacents, plutôt que comme "solution" en tant que telle.

### ARX
Déjà détaillé précédemment — toujours activement maintenu (v3.9.2, septembre 2025), pertinent pour des extraits de logs déjà structurés en tabulaire avec besoin de garanties formelles (k-anonymat).

---

## B. Passerelles de confidentialité pour pipelines LLM/RAG

Pertinent seulement si une partie de vos logs anonymisés a vocation à être injectée dans un LLM (analyse assistée, RAG sur les incidents...).

### **[NOUVEAU] LiteLLM / Bifrost + Presidio + detect-secrets**
- **Nature :** proxys/passerelles LLM qui interceptent le trafic sortant vers les fournisseurs de modèles
- **Technique :** combinent Presidio (détection PII) et detect-secrets de Yelp (détection d'identifiants/secrets, pas de redaction seule) pour scanner puis rédiger le contenu avant qu'il ne quitte votre infrastructure
- **Intérêt pour vous :** pattern d'architecture réutilisable — "détecteur de secrets + moteur PII devant un proxy" — plus qu'un outil unique à installer.

### **[NOUVEAU] TSZ (Thyris Safe Zone)**
- **Nature :** moteur de détection PII et garde-fous open source pour pipelines LLM, publié décembre 2025
- **Statut :** très récent, communauté naissante (Show HN décembre 2025)
- **Intérêt pour vous :** à surveiller plutôt qu'à adopter immédiatement compte tenu de sa jeunesse.

---

## C. Réseau / pcap encore pertinents

### CryptoPAn (algorithme, pas un outil packagé)
Toujours la référence pour la pseudonymisation d'IP à préservation de préfixe ; plusieurs réimplémentations Python maintenues existent sur PyPI/GitHub. Le meilleur rapport effort/résultat si vous devez anonymiser des IP dans des logs.

### TraceWrangler
Déjà détaillé — seul outil GUI pcap encore activement mis à jour (2024+).

### PktAnon
Déjà détaillé — semi-actif, encore packagé dans les dépôts BSD/Debian.

---

## D. Plugins de pipelines de collecte de logs (production, actifs)

Tous déjà détaillés précédemment, listés ici pour mémoire car "récents et réutilisables" au sens où ils sont en développement actif :
- **Vector.dev** (VRL, fonction `redact()`) — le plus jeune et le plus activement développé de sa catégorie
- **syslog-ng PatternDB** + règles `rewrite`/`subst`
- **Fluentd** `fluent-plugin-anonymizer` et `fluent-plugin-gcp-dlp-filter`
- **Logstash** `anonymize` / `fingerprint` / `mutate+gsub`
- **OpenObserve** (moteur de redaction intégré, 144 règles prédéfinies)

---

## E. SIEM / cloud-native / commercial (zéro ou peu de code)

### Datadog — deux produits distincts
- **Sensitive Data Scanner (cloud)** : déjà détaillé, scan côté backend Datadog après ingestion.
- **[NOUVEAU] Observability Pipelines** : produit distinct, redaction **on-prem/à l'edge, avant que la donnée ne quitte votre infrastructure** — plus de 90 règles prêtes à l'emploi, dictionnaires de mots-clés pour réduire les faux positifs (ex. distinguer un SSN d'un simple numéro de ticket), redaction totale/partielle/hachage configurable par règle. Pertinent si vous voulez le confort d'un catalogue de règles Datadog sans envoyer vos logs bruts à leur cloud.

### AWS CloudWatch Logs — Data Protection Policies
Déjà détaillé — plus de 100 data identifiers managés, ML + pattern matching.

### Google Cloud Sensitive Data Protection (ex-DLP)
Déjà détaillé — plus de 200 infoTypes, chiffrement préservant le format.

### **[NOUVEAU] Azure Monitor / Microsoft Sentinel — transformations à l'ingestion**
- **Technique :** les Data Collection Rules (DCR) appliquent des requêtes **KQL (Kusto Query Language)** aux données avant leur stockage dans le workspace Log Analytics — permet de masquer ou supprimer des informations personnelles (ex. ne garder que les derniers chiffres d'un numéro de sécurité sociale ou de carte bancaire) directement à l'ingestion, sans coût de filtrage supplémentaire pour les workspaces liés à Sentinel
- **Statut :** natif et activement documenté (dernière mise à jour mai 2026)
- **Intérêt pour vous :** si votre SI utilise déjà Azure Monitor/Sentinel pour la collecte, c'est l'équivalent exact d'AWS Data Protection Policies ou Google Cloud DLP côté Microsoft — mais nécessite d'écrire les transformations en KQL plutôt qu'en JSON déclaratif.

### Splunk
Déjà détaillé (SEDCMD, Edge Processor).

### **[NOUVEAU] IBM Guardium / Protegrity**
- **Nature :** plateformes commerciales de protection et masquage de données, orientées bases de données et pipelines de données d'entreprise plutôt que logs spécifiquement
- **Intérêt pour vous :** mentionnées ici pour l'exhaustivité de votre état de l'art côté "solutions d'entreprise généralistes", mais probablement disproportionnées et coûteuses pour un besoin ciblé sur des logs — à évoquer brièvement plutôt qu'à évaluer en détail.

### BigID, Immuta, Nightfall, Skyflow
Plateformes de gouvernance/DLP généralistes déjà mentionnées en survol dans le premier document — mêmes remarques : pertinentes à citer comme catégorie "SaaS de gouvernance des données" dans votre état de l'art, mais rarement le bon choix pour un besoin spécifique et local d'anonymisation de logs.

---

## Synthèse : les 5 candidats les plus directement réutilisables pour votre SI

Compte tenu de votre absence de contrainte de performance et de votre besoin d'exhaustivité technique plutôt que de rapidité de déploiement :

1. **Microsoft Presidio** — le plus documenté, le plus flexible en Python, communauté la plus large.
2. **log-sanitizer** — wrapper Presidio déjà orienté vers votre cas d'usage exact (logs à assainir avant partage).
3. **CryptoPAn (réimplémentation Python)** — pour la partie IP spécifiquement, technique éprouvée et légère.
4. **Philterd/Phileas** — si vous préférez une configuration déclarative (PhiSQL) à du code Python, et voulez du chiffrement réversible préservant le format plutôt que du simple masquage.
5. **syslog-ng PatternDB ou Vector.dev VRL** — si vos logs transitent déjà par un pipeline de collecte, c'est le point d'intégration le moins coûteux, sans dépendre d'un cloud spécifique.
