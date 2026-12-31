# Rendu

## Partie 4 — Écrire le script de déploiement

**1. Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ? Qu'est-ce que cela apporte pour un retour en arrière ?**

Le script vérifie d'abord, avec `ollama list | grep -q "^$NOM "`, si le modèle `NOM:VERSION` existe déjà dans Ollama. Si c'est le cas, il saute le téléchargement (2 Go), la vérification et la création. Il se contente de basculer le `.env` sur ce modèle. Le déploiement est donc idempotent : relancer le pipeline avec la même version ne refait pas le travail.

Pour un retour en arrière, il suffit de remettre `MODEL_VERSION=v1` dans `deploy/modele.env` et de faire un commit. Comme `eps-assistant:v1` est encore présent dans Ollama, le pipeline ne télécharge rien et bascule l'application en quelques secondes. Le retour en arrière ne dépend ni de S3 ni du réseau.

**2. Que se passe-t-il si `MODEL_SHA256` ne correspond pas au fichier téléchargé ? Le `.env` est-il modifié ?**

`sha256sum -c` échoue. Le script supprime alors le fichier téléchargé, affiche « Empreinte différente… Déploiement annulé. » et s'arrête avec `exit 1`. Le job du pipeline passe en échec.

Le `.env` n'est pas modifié : les commandes `sed` et `printf` qui le mettent à jour se trouvent après ce test, et le script s'arrête avant de les atteindre. L'application continue donc de servir l'ancien modèle. Un fichier corrompu ou une empreinte fausse ne peut pas casser la production.

**3. Le modèle est créé sous le nom `eps-assistant:v1`, et non `eps-assistant`. Pourquoi est-ce utile ?**

Le tag de version donne un nom distinct à chaque version. Ainsi, `eps-assistant:v1` et `eps-assistant:v2` coexistent dans Ollama, et créer v2 n'écrase pas v1. On sait toujours exactement quelle version tourne : `MODEL=eps-assistant:v1` dans `.env`, ce qui correspond au dossier `eps-assistant/v1/` du registre. C'est aussi ce qui permet la vérification « déjà présent » de la question 1, et donc le retour en arrière immédiat. Avec un seul nom `eps-assistant`, chaque déploiement remplacerait le précédent : impossible de revenir en arrière sans tout retélécharger, et impossible de savoir quelle version est en service.
