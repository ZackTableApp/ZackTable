<p align="center">
  <img src="../Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">
  <strong>AI writes the code. You verify the data.</strong><br>
  PostgreSQL · MySQL · SQLite<br>Une app Mac que je façonne à la main avec SwiftUI et AppKit.
</p>
<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <strong>Français</strong> ·
  <a href="README.es.md">Español</a>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/releases/download/v2027.01.02-16/ZackTable-2027.01.02-16-arm64-preview.dmg"><strong>⬇ Télécharger la version d’essai pour Mac (.dmg)</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/releases/tag/v2027.01.02-16">Notes de version et SHA-256</a><br>
  <strong>2027.01.02 · Build 16</strong> · Puce Apple · macOS 14 ou version ultérieure<br>
  <em>Cette version d’essai porte une signature ad hoc et n’a pas été notariée par Apple. macOS peut bloquer le premier lancement.</em>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>Proposer une idée</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">Poser une question</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">Signaler un bug</a>
</p>

En allemand, *zack !* *【tsak】* veut dire « et hop ! »

Je suis développeur indépendant et je vis en Allemagne. J’ai créé ZackTable pour ce petit moment où tous les tests sont au vert et où j’ai quand même envie de vérifier un dernier détail dans la base.

> « Le ticket #42 est clos. » Parfait. Et les deux notes, elles sont toujours là ?

C’est le genre de débogage que je préfère. Une petite question, un raccourci, deux lignes à vérifier. Appuyez sur **⌘P** pour accéder à une table, sélectionnez une ligne et ouvrez l’inspecteur. S’il y a une clé étrangère, suivez-la jusqu’à l’enregistrement associé.

![ZackTable en vue partagée avec une requête et une table de commandes fictives](../Images/Preview.png)

<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>

## Faites un essai sur votre Mac

Cliquez sur **New Connection** et choisissez PostgreSQL, MySQL ou un fichier SQLite local. Commencez par une base de test. Pour faire un simple tour de l’app, choisissez **Use Without Saving**.

Voici une petite requête pour essayer l’éditeur SQL. Elle fonctionne sur les trois moteurs sans créer de table.

```sql
SELECT 42 AS ticket_id, 'closed' AS status, NULL AS assignee, '' AS note;
```

Regardez les deux derniers champs dans l’inspecteur. L’un contient la valeur SQL `NULL`, l’autre une chaîne vide. Dans une grille, les deux peuvent sembler identiques. Pour votre code, ça peut tout changer.

## Que propose cette version d’essai ?

- **Parcourez et modifiez vos données.** Examinez les colonnes, les clés et les index. Vérifiez vos modifications avant de les enregistrer. MySQL et SQLite sont verrouillés au départ. Vous pouvez activer la modification des tables pour la session en cours. Les éditeurs SQL de ces deux moteurs restent en lecture seule.
- **Vérifiez un changement.** Avec PostgreSQL, épinglez un résultat comme référence, relancez la requête et comparez les résultats. Enregistrez vos vérifications récurrentes avec Verify.
- **Partagez un petit échantillon.** Avec Shield, vous choisissez les colonnes et les règles de masquage. Vérifiez l’échantillon avant de le partager. Le masquage seul ne garantit pas l’anonymat.

## Que reste-t-il sur mon Mac ?

Vos requêtes sont envoyées au serveur de votre choix ou exécutées sur votre fichier SQLite local. Le serveur peut les consigner. Aucun compte ZackTable n’est nécessaire et l’app n’utilise aucun service d’analyse d’audience. Je ne reçois ni votre SQL ni vos résultats. Si vous envoyez un échantillon à un assistant externe, son fournisseur peut le recevoir.

Les nouveaux espaces de travail sont enregistrés sans chiffrement. Selon vos réglages, ils peuvent contenir les paramètres de connexion, des brouillons SQL, l’historique et les anciennes valeurs des champs modifiés. Consultez **Settings → General** avant de partager un fichier. Déconnectez-vous d’abord. **Prepare for Uninstall…** permet ensuite d’examiner et de supprimer les données locales de l’app. Les exports, sauvegardes et copies synchronisées peuvent subsister.

## Construisons ZackTable ensemble

J’écris le code Swift. Vous savez où vous cliquez cinq fois alors qu’une seule devrait suffire. 😉

- 💡 [Proposez une idée](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas) — « Je passe sans arrêt d’un onglet à l’autre juste pour vérifier une valeur. »
- 🙋 [Posez une question](https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a) — Quel moteur utilisez-vous et à quelle étape avez-vous bloqué ?
- 🐛 [Signalez un bug](https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md) — Un petit exemple que je peux exécuter m’aide plus qu’une page de logs.
- 🛠️ [Montrez ce que vous avez créé](https://github.com/ZackTableApp/ZackTable/discussions/categories/show-and-tell) — Partagez une requête de vérification astucieuse avec des données fictives.

Écrivez dans la langue de votre choix. Le code source de l’app est privé. Ici, vous pouvez faire évoluer ZackTable sans écrire une seule ligne de Swift.

> 🎁 **Si je retiens votre idée, vous pourrez utiliser ZackTable gratuitement à vie**, avec les mêmes mises à jour que les personnes qui ont acheté l’app.

<details>
<summary><strong>Comment fonctionne le programme d’idées ?</strong></summary>

1. Dites-moi ce que vous avez essayé et ce qui vous a ralenti. Si une discussion existe déjà, ajoutez-y votre exemple.
2. Si je retiens votre idée, je vous répondrai dans la discussion. À la sortie de la nouvelle version, j’y indiquerai le numéro de build et la marche à suivre pour essayer la modification.
3. Je vous confirmerai comment obtenir l’app avant sa sortie sur le Mac App Store. Si Apple autorise les codes promotionnels pour ce programme, je vous enverrai le vôtre en privé. [Utilisez-le](https://support.apple.com/fr-fr/guide/app-store/fir075860b0c/mac) avant son expiration. Aucun achat, aucune note ni aucun avis ne sont nécessaires.

</details>

**Les messages sont publics.** Utilisez des exemples fictifs et vérifiez vos captures d’écran avant de les publier. Ne partagez ni mots de passe, ni chaînes de connexion, ni données clients, ni fichiers d’espace de travail, ni rapports de sécurité.

<p align="center"><strong>Code fast. Check faster. Zack! ⚡⚡</strong></p>
