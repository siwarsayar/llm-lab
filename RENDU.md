## Évaluation 3 — Partie 9 : Questions de synthèse

### 1. Pourquoi le fichier du modèle n'est-il pas dans le dépôt Git ? Qu'est-ce qui y est à la place ?

Le fichier du modèle est volumineux (environ 1,9 Go), ce qui rend son stockage dans Git inadapté. Il est donc hébergé dans un registre S3. Le dépôt Git contient uniquement les informations nécessaires à son déploiement : son nom, sa version, son chemin S3, son empreinte SHA-256 et le prompt système dans `deploy/modele.env`.

### 2. À quoi sert l'empreinte SHA-256 ? Que se passerait-il si quelqu'un remplaçait le fichier dans S3 sans changer `deploy/modele.env` ?

L'empreinte SHA-256 permet de vérifier l'intégrité du fichier téléchargé. Si le fichier dans S3 est remplacé sans mettre à jour l'empreinte dans `modele.env`, la vérification échoue et le script annule le déploiement. Cela évite d'utiliser un modèle différent ou corrompu.

### 3. Pourquoi générer une URL d'envoi dans CloudShell plutôt que de coller des identifiants AWS dans Colab ?

Cette méthode évite d'exposer les identifiants AWS dans Google Colab. CloudShell génère une URL temporaire permettant l'envoi du fichier vers S3 sans transmettre directement les clés d'accès AWS au notebook. Cela améliore la sécurité des identifiants.

### 4. À quoi sert le versionnage du bucket si le chemin S3 contient déjà la version (v1, v2) ?

Le chemin S3 permet de conserver plusieurs versions logiques du modèle, comme v1 et v2. Le versionnage du bucket conserve également les anciennes versions d'un même objet lorsqu'il est modifié ou remplacé sous la même clé. Il permet donc de récupérer un fichier précédent en cas d'erreur ou de suppression.

### 5. Pourquoi le retour à v1 a-t-il été si rapide ? Que faudrait-il prévoir si l'on déployait 20 versions successives ?

Le retour à v1 a été rapide parce que le modèle était déjà présent dans Ollama sur l'instance EC2. Le script a détecté sa présence et n'a pas eu besoin de le télécharger à nouveau. Avec 20 versions, il faudrait prévoir suffisamment d'espace disque, une politique de nettoyage des anciens modèles et une stratégie de conservation des versions importantes pour permettre les retours arrière.

Bonus A — Test de basculement direct entre v1 et v2 réalisé avec succès.

10.5 — Questions

1. Quel modèle est en service après le dernier commit ?

mon-assistant:v2.

2. Pourquoi ?

Le pipeline CI/CD utilise toujours deploy/modele.env comme configuration principale. Comme ce fichier indique mon-assistant et v2, chaque nouveau déploiement réactive automatiquement cette version, même si un changement manuel avait été effectué auparavant.
