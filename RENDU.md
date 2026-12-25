1. Déploiement de l'infrastructure et de l'application
1.1. Pourquoi utiliser une infrastructure reproductible ?
L'infrastructure définie avec CloudFormation permet de recréer les ressources AWS de manière cohérente et reproductible. Au lieu de configurer manuellement chaque ressource, le modèle décrit les paramètres nécessaires : instance EC2, type d'instance, stockage, règles réseau et profil IAM. Cela facilite la maintenance et la reconstruction de l'environnement.
1.2. Pourquoi utiliser un rôle IAM pour l'instance ?
Le rôle IAM attribué à l'instance EC2 lui fournit les autorisations AWS nécessaires sans enregistrer de clés d'accès permanentes dans le code ou dans les fichiers de configuration. L'application et les scripts exécutés sur l'instance peuvent ainsi accéder aux services autorisés en utilisant les identifiants temporaires fournis par AWS.
1.3. Quel est le rôle de Docker Compose ?
Docker Compose décrit et démarre les différents services de l'application, notamment l'API et Ollama. Il centralise leur configuration, leurs variables d'environnement, leurs volumes et leurs dépendances. La commande docker compose up -d permet de démarrer les services en arrière-plan.
2. Pipeline CI/CD — Lab 5
2.1. Quelle est la différence entre CI et CD dans ce projet ?
L'intégration continue (CI) correspond au job test : il installe les dépendances nécessaires et exécute les tests automatisés avec pytest. La livraison/déploiement continu (CD) correspond au job deploy : après la réussite des tests, il construit l'image Docker, la publie dans Amazon ECR et déploie la nouvelle version sur l'instance EC2.
2.2. Pourquoi exécuter les tests avant le déploiement ?
Les tests servent de contrôle qualité. Si un test échoue, le job de déploiement ne doit pas être exécuté. Cela évite de publier une version qui ne respecte pas les comportements attendus. Le test volontairement provoqué avec une valeur trop élevée de MAX_CARACTERES a montré que le pipeline bloque le déploiement lorsqu'un test échoue.
2.3. Pourquoi utiliser un runner GitHub auto-hébergé ?
Le runner auto-hébergé exécute le job de déploiement directement sur l'instance EC2. Il peut utiliser le rôle IAM de cette instance pour accéder aux services AWS autorisés, notamment ECR, sans stocker de clés AWS permanentes dans les secrets GitHub.
2.4. Comment le retour à une version précédente a-t-il été vérifié ?
Le workflow a été relancé sur le commit correspondant à la version précédente, puis sur le commit le plus récent. Cela a permis de vérifier que l'application pouvait revenir à une version antérieure et ensuite être redéployée sur la version actuelle.
3. Modèle spécialisé — Lab 6
3.1. Quel est l'intérêt d'un modèle spécialisé ?
Un modèle spécialisé est adapté à un domaine précis à partir d'exemples et de données ciblés. Dans ce TP, le modèle eps-assistant a été utilisé pour répondre aux questions relatives à l'École Polytechnique de Sousse. L'évaluation réalisée dans le TP a montré une meilleure restitution des informations de l'école par rapport au modèle général llama3.2:3b.
3.2. Quelles limites ont été observées ?
Le modèle peut encore produire des informations non présentes dans ses données d'entraînement, confondre des notions proches ou mal interpréter une question. Des essais ont notamment montré des réponses inventées sur certains services et des confusions entre des échéances administratives différentes. Un modèle spécialisé ne garantit donc pas à lui seul l'absence d'hallucinations.
3.3. Pourquoi un modèle spécialisé doit-il être évalué ?
Il faut mesurer ses réponses sur un ensemble de questions connues et vérifier leur exactitude. Une réponse fluide n'est pas nécessairement correcte. L'évaluation permet de comparer les modèles et de repérer les sujets sur lesquels ils restent peu fiables.
4. Recherche documentaire RAG — Lab 7
4.1. Quelle est la différence entre fine-tuning et RAG ?
Le fine-tuning adapte les paramètres du modèle à partir d'exemples d'entraînement. Pour modifier les connaissances apprises, il peut être nécessaire de réentraîner le modèle. Le RAG conserve les informations dans une base documentaire externe et récupère les passages pertinents au moment de chaque question. Les documents peuvent donc être mis à jour sans réentraîner le modèle.
4.2. Comment fonctionne le RAG dans ce projet ?
Au démarrage, le contenu de app/connaissances.md est découpé en passages. Le modèle d'embeddings bge-m3 transforme ces passages en vecteurs. Lorsqu'une question arrive, son embedding est calculé et les passages les plus proches sont récupérés. Les passages suffisamment similaires sont ensuite ajoutés au contexte transmis au modèle génératif.
4.3. À quoi servent les paramètres RAG ?
- RAG=1 active la recherche documentaire ; RAG=0 la désactive.
- EMBED_MODEL=bge-m3 désigne le modèle qui calcule les embeddings.
- RAG_K=3 limite le nombre de passages récupérés à trois.
- RAG_SEUIL=0.45 fixe le seuil minimal de similarité ; les passages en dessous sont écartés.
4.4. Pourquoi le RAG améliore-t-il les réponses ?
Le RAG apporte au modèle des informations documentaires pertinentes au moment de la génération. Dans les évaluations du TP, il a amélioré le rappel du modèle général llama3.2:3b (de 43,7 % sans RAG à 71,7 % avec RAG). Pour eps-assistant, le rappel mesuré était de 100 % avec et sans RAG sur le jeu de questions utilisé. Ces résultats dépendent du jeu d'évaluation et ne garantissent pas la même performance sur toutes les questions.
4.5. Comment mettre à jour les connaissances de l'assistant ?
Il suffit de modifier app/connaissances.md, d'ajouter les informations sous forme de paragraphes structurés, puis de laisser le pipeline redéployer l'application. Le contenu est réindexé au démarrage. L'ajout du paragraphe relatif à la session TEF du 14 novembre 2026 a permis de vérifier la mise à jour : l'application est passée de 53 à 54 passages et a répondu à la question avec une source documentaire.
4.6. Quelles sont les limites du RAG ?
La qualité de la réponse dépend de la qualité des documents, du découpage en passages, du modèle d'embeddings et du seuil de similarité. Si aucun passage pertinent n'est trouvé, le modèle peut manquer de contexte. Il faut donc vérifier les sources récupérées et éviter de considérer automatiquement toute réponse générée comme exacte.
5. Évaluation 1 — Registre de modèles et déploiement par pipeline
5.1. Pourquoi stocker les modèles dans S3 plutôt que dans Git ?
Les fichiers de modèles sont volumineux (environ 1,9 Gio dans ce TP). Git n'est pas adapté au stockage et à l'historisation de fichiers binaires aussi lourds. Le registre S3 stocke les fichiers de modèles, tandis que Git conserve les informations nécessaires à leur déploiement dans deploy/modele.env : nom, version, chemin S3, empreinte SHA-256 et prompt système.
5.2. À quoi sert le versionnage du bucket S3 ?
Le versionnage conserve les différentes versions des objets stockés sous une même clé S3. Il permet de récupérer une version antérieure si un objet est remplacé accidentellement. Dans le TP, les modèles v1 et v2 ont également été rangés dans des chemins distincts afin de les identifier clairement.
5.3. Pourquoi vérifier l'empreinte SHA-256 avant de créer le modèle ?
L'empreinte SHA-256 permet de vérifier que le fichier téléchargé correspond exactement au fichier attendu. Si l'empreinte ne correspond pas à MODEL_SHA256, le script supprime le fichier téléchargé et interrompt le déploiement. Le fichier .env de l'application n'est pas modifié avant la réussite de cette vérification.
5.4. Pourquoi le script vérifie-t-il si le modèle existe déjà dans Ollama ?
Si le modèle demandé est déjà présent dans Ollama, le script évite de le télécharger et de le recréer. Cela accélère les déploiements et facilite le retour à une version déjà installée.
5.5. Pourquoi nommer les modèles avec une version ?
Un nom versionné, par exemple eps-assistant:v1, permet de conserver plusieurs versions du modèle et de basculer entre elles sans écraser systématiquement le modèle précédent.
6. Évaluation 2 — Publication de v2 et retour arrière
6.1. Quelle voie a été choisie pour obtenir v2 ?
La voie B a été choisie : utilisation du modèle fourni par l'enseignant, sans entraînement personnel dans Google Colab. Le modèle a été téléchargé, puis publié dans le registre S3 sous mon-assistant/v2/model.gguf.
6.2. Comment le déploiement de v2 est-il déclenché ?
Le fichier deploy/modele.env a été mis à jour avec les informations de mon-assistant:v2 : nom, version, URI S3, empreinte SHA-256 et prompt système. Un commit sur GitHub déclenche le pipeline, qui télécharge le modèle, vérifie son empreinte, le crée dans Ollama et bascule l'application sur cette version.
6.3. Comment le retour à v1 a-t-il été réalisé ?
L'exécution GitHub Actions correspondant au commit de v1 a été relancée. Le script a détecté que eps-assistant:v1 était déjà présent dans Ollama et a affiché « Déjà présent dans Ollama : rien à télécharger ». Il a ensuite mis à jour la configuration de l'application pour revenir à v1. L'exécution du commit récent a ensuite permis de revenir à v2.
6.4. Pourquoi le retour arrière est-il rapide ?
Le modèle v1 était déjà installé localement dans Ollama. Le script n'a donc pas eu besoin de télécharger à nouveau le fichier de près de 1,9 Gio. Pour conserver de nombreuses versions, il faut toutefois prévoir suffisamment d'espace disque et définir une politique de nettoyage des anciens modèles.
7. Évaluation 3 — Personnalisation de l'interface et questions
7.1. Quelles personnalisations ont été apportées ?
L'interface app/static/index.html a été personnalisée :
- couleur principale remplacée par #0f766e ;
- bandeau d'en-tête coloré avec texte blanc ;
- ajout d'un sous-titre dans l'en-tête ;
- champ du code d'accès conservé sur fond blanc ;
- bulles de conversation stylisées et différenciées entre utilisateur et assistant ;
- message de bienvenue personnalisé ;
- titre de page adapté.
Les identifiants HTML utilisés par le JavaScript ont été conservés pour ne pas casser les interactions.
7.2. Pourquoi le premier test de l'interface a-t-il échoué ?
Le test test_page_accueil vérifiait encore la présence de l'ancien texte « LLM Lab ». Après la personnalisation, le titre de la page avait changé. Le test a donc été adapté pour vérifier la présence de « Assistant de ». Après cette correction, les tests et le déploiement ont réussi.
7.3. Pourquoi faut-il adapter les tests lorsqu'une interface évolue ?
Les tests doivent vérifier le comportement attendu de la version actuelle. Lorsqu'un texte ou un élément visible change volontairement, le test correspondant doit être mis à jour tout en continuant à vérifier que la page répond correctement et affiche son titre.
8. Questions de synthèse — stockage, sécurité et exploitation
8.1. Pourquoi ne pas stocker les clés AWS dans GitHub ?
Le projet utilise le rôle IAM de l'instance EC2 et le runner auto-hébergé. Cela évite de placer des clés d'accès AWS permanentes dans le dépôt ou dans les secrets GitHub. Les permissions sont gérées côté AWS par le rôle attribué à l'instance.
8.2. Quel est le rôle de l'URL présignée dans la procédure d'envoi depuis Colab ?
Une URL présignée autorise temporairement une opération précise sur un objet S3. Elle permet à Colab d'envoyer le fichier sans recevoir les clés AWS du compte. Elle doit être utilisée avant son expiration et ne doit pas être publiée dans un dépôt public.
8.3. Que se passe-t-il si le fichier S3 est remplacé sans mettre à jour son empreinte ?
Le contrôle SHA-256 échoue puisque le contenu téléchargé ne correspond plus à l'empreinte déclarée dans le fichier de configuration. Le script interrompt alors le déploiement au lieu d'activer un fichier inattendu.
8.4. Que faut-il prévoir si le registre contient beaucoup de versions ?
Il faut surveiller l'espace disque de l'instance et le coût de stockage S3. Les anciennes versions Ollama qui ne sont plus nécessaires peuvent être supprimées selon une politique de rétention, tout en conservant les versions indispensables au retour arrière. Le versionnage S3 nécessite également une gestion des anciennes versions d'objets.
9. Bonus A — Basculement direct entre plusieurs profils
9.1. Quel est l'objectif des fichiers v1.env et v2.env ?
Ils contiennent chacun la configuration complète d'une version du modèle. Ils permettent de choisir explicitement un profil de déploiement sans réécrire manuellement toutes les variables du modèle.
9.2. Quelle modification a été faite dans deployer_modele.sh ?
La ligne de chargement de configuration a été remplacée par :
source "${1:-deploy/modele.env}"
Le script accepte ainsi un fichier de configuration passé en argument. Si aucun argument n'est fourni, il utilise deploy/modele.env, qui reste le profil principal du pipeline.
9.3. Comment effectuer un basculement manuel ?
Depuis le répertoire /opt/llm, les commandes utilisées sont :
bash deploy/deployer_modele.sh deploy/v1.env && docker compose up -d --no-build
Pour revenir à v2 :
bash deploy/deployer_modele.sh deploy/v2.env && docker compose up -d --no-build
Le basculement entre eps-assistant:v1 et mon-assistant:v2 a été testé. L'en-tête de l'application a permis de vérifier le modèle actif.
9.4. Pourquoi un commit ultérieur peut-il remettre v2 en service ?
Le pipeline utilise le profil principal deploy/modele.env, et non le dernier profil passé manuellement au script. Comme deploy/modele.env est configuré sur mon-assistant:v2, un nouveau déploiement déclenché par un commit réactive v2.
9.5. Quel modèle était actif après le dernier commit ?
mon-assistant:v2, car le fichier principal deploy/modele.env était configuré sur cette version et le dernier pipeline a terminé avec succès.
10. Bonus B
Le bonus B concerne l'entraînement d'un modèle personnel dans Google Colab (voie A). La voie B ayant été choisie pour ce TP, ce bonus n'a pas été réalisé et ne doit pas être présenté comme effectué.
11. État final du projet
Les éléments suivants ont été réalisés et vérifiés pendant le TP :
- registre S3 créé avec versionnage activé ;
- modèle v1 publié dans S3 ;
- modèle v2 de l'enseignant publié dans S3 ;
- pipeline GitHub Actions avec jobs de test et de déploiement ;
- déploiement et retour arrière entre v1 et v2 ;
- RAG activé avec bge-m3 et indexation des connaissances ;
- ajout d'une information TEF dans app/connaissances.md et vérification de sa récupération ;
- interface personnalisée ;
- en-tête de l'application affichant le modèle actif ;
- bonus A de basculement direct entre profils réalisé.
Modèle configuré pour le déploiement principal : mon-assistant:v2.

Attention : ne pas supprimer le bucket S3, ses versions, l'instance EC2 ou les ressources AWS tant que l'enseignant peut encore vérifier le projet ou tant que les captures et livrables ne sont pas sauvegardés.
