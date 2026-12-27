<p align="center">
  <img src="../Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">
  <strong>AI writes the code. You verify the data.</strong><br>
  Un client de bases de données natif pour Mac, pensé pour le développement avec l’IA.
</p>
<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <strong>Français</strong> ·
  <a href="README.es.md">Español</a>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/releases/download/v2026.12.27-13/ZackTable-2026.12.27-13-arm64-preview.dmg"><strong>⬇ Télécharger la version d’essai pour Mac (.dmg)</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/releases/tag/v2026.12.27-13">Notes de version et SHA-256</a><br>
  <strong>2026.12.27 · Build 13</strong> · Puce Apple · macOS 14 ou version ultérieure<br>
  <em>Cette version d’essai porte une signature ad hoc et n’a pas été notariée par Apple. macOS peut bloquer le premier lancement.</em>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>Proposer une idée</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">Poser une question</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">Signaler un bug</a>
</p>

En allemand, *zack !* *【tsak】* veut dire « et hop ! »

Votre assistant IA vous dit que le ticket est clos. Vraiment ? Appuyez sur **⌘P**, tapez quelques lettres et *zack !* Voilà votre table. Vérifiez le statut, puis les notes associées. Sont-elles toujours là toutes les deux ?

**ZackTable** est une app Mac légère et native, développée avec SwiftUI et AppKit. Cliquez sur **New Connection** et choisissez une icône. Avec **PostgreSQL**, vous pouvez interroger une base et vérifier vos modifications. **MySQL** permet de consulter un serveur et **SQLite** d’ouvrir un fichier local, tous deux en lecture seule. Vous pouvez aussi saisir `pg` puis appuyer sur Retour. L’app est disponible en anglais, allemand, chinois simplifié et espagnol.

- ⌨️ **C’était `created_at` ou `created_on` ?** Au fil de la frappe, l’éditeur SQL vous suggère les tables et les colonnes de votre base. Ouvrez un autre onglet pour comparer les résultats sans perdre votre première requête.
- 🔒 **Vérifiez avant de vous connecter.** Cliquez sur une icône pour ouvrir un formulaire ou choisir un fichier. La connexion au serveur démarre quand vous cliquez sur **Connect**. Aucun compte ZackTable ni collecte de statistiques d’utilisation.
- ✏️ **Modifier une ligne PostgreSQL.** Double-cliquez sur une cellule modifiable d’une table ayant une clé primaire. Appuyez sur **⌘S** pour vérifier et confirmer les changements. Les bases distantes sont verrouillées au départ.
- 🧹 **Votre Mac, vos règles.** Choisissez **Use Without Saving** pour conserver l’historique de vos nouvelles requêtes uniquement en mémoire vive, ou sélectionnez un dossier pour votre espace de travail. Avant de désinstaller l’app, ouvrez **Settings → Prepare for Uninstall…** pour passer en revue vos espaces de travail et vos préférences. Vous choisissez ce que vous voulez supprimer.

![ZackTable en vue partagée : à gauche, une requête joignant deux tables et ses résultats ; à droite, la table orders, avec des données fictives](../Images/Preview.png)

<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>

## Pourquoi j’ai créé ZackTable

Je voulais savoir où allaient mes requêtes et ce qu’une app de base de données laissait sur mon Mac. Avec ZackTable, vous pouvez le vérifier vous-même.

**Où vont mes requêtes ?** Les requêtes PostgreSQL et MySQL vont au serveur que vous choisissez. Il peut les consigner. SQLite exécute les requêtes sur votre Mac. ZackTable ne m’envoie ni vos requêtes ni leurs résultats.

**Que reste-t-il sur mon Mac ?** Les sessions MySQL et SQLite sont temporaires. Un espace de travail PostgreSQL enregistré peut contenir en clair les paramètres de connexion, l’historique SQL si vous l’activez et un journal des modifications avec les anciennes et nouvelles valeurs. Le champ du mot de passe et les tableaux de résultats en sont exclus. Consultez **Settings → Local Data** avant de partager un fichier. Les sauvegardes et copies synchronisées peuvent subsister.

**Faites le test.** Exécutez `SELECT 6 * 7` dans une base de test. Vous verrez `42`. Si vous activez l’historique dans un espace PostgreSQL enregistré, vous y retrouverez la requête. Les exports CSV et JSON de MySQL et SQLite contiennent les valeurs d’origine sans masquage.

## Construisons ZackTable ensemble

💡 **Une seule phrase peut suffire pour votre première contribution.**

Je suis développeur et je vis en Allemagne. Mon assistant IA sait coder en Swift, mais je ne l’ai jamais entendu dire en soupirant « Il faut vraiment que je clique cinq fois pour ça ? » Ça vous rappelle quelque chose ? 😉

Ce que j’aime dans l’open source, c’est que chacun peut faire évoluer les outils qu’il utilise. Le code source de ZackTable est privé, mais la discussion est ouverte à tous.

> « Dans une commande, est-ce que je pourrais cliquer sur `customer_id` pour ouvrir directement la fiche du client ? »

[Partagez votre idée](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas) dans la langue de votre choix. Pas besoin d’écrire du code ni d’ouvrir une pull request.

> 🎁 **Si je retiens votre idée, vous pourrez utiliser ZackTable gratuitement à vie**, avec les mêmes mises à jour que les personnes qui ont acheté l’app.

Si Apple autorise les codes promotionnels pour ce programme, je vous enverrai le vôtre en privé dès la sortie de ZackTable sur le Mac App Store. Je vous confirmerai avant le lancement comment obtenir l’app.

<details>
<summary><strong>De votre première idée à votre exemplaire gratuit</strong></summary>

1. **Dites-moi ce qui vous a ralenti.** Que cherchiez-vous à faire ? Comment aimeriez-vous que ça fonctionne ? Si quelqu’un a déjà proposé cette idée, ajoutez votre exemple à la discussion.
2. **Suivez la discussion.** Si je retiens votre idée, je vous y répondrai pour expliquer ce que je compte changer. Une fois la modification publiée, j’y indiquerai le numéro de version et la marche à suivre pour l’essayer.
3. **Obtenez la version complète de l’app.** Si vous recevez un code, [utilisez-le dans le Mac App Store](https://support.apple.com/fr-fr/guide/app-store/fir075860b0c/mac) avant son expiration. Aucun achat, aucune note ni aucun avis ne sont nécessaires.

</details>

**Ne publiez pas de données privées.** Utilisez des exemples fictifs et vérifiez vos captures d’écran avant de les publier. Ne partagez ni mots de passe, ni chaînes de connexion, ni données clients, ni fichiers d’espace de travail.

<p align="center"><strong>Code fast. Check faster. Zack! ⚡</strong></p>
