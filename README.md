# Jovis Worship Studio

Logiciel de projection pour les cultes : chants, Bible, annonces, prédication, médias, sur l'écran de l'église.
Pour Windows 10 et 11 (64 bits).

Ce dépôt ne contient pas le code du logiciel : seulement les **versions à télécharger**.

## Télécharger

Ouvrez la page **[Dernière version](https://github.com/worshipstudio/jovis-worship-studio-releases/releases/latest)**
et téléchargez le fichier **`Jovis-Worship-Studio-Setup-X.Y.Z.exe`** (dans « Assets », en bas de la page).

Les autres fichiers de la page servent aux mises à jour et à la vérification : vous n'avez pas besoin de les
télécharger.

| Fichier | À quoi il sert |
| --- | --- |
| `Jovis-Worship-Studio-Setup-X.Y.Z.exe` | l'installateur : c'est celui qu'il vous faut |
| `Jovis-X.Y.Z.jwupdate` | le paquet de mise à jour, signé par l'éditeur (utilisé par le logiciel) |
| `latest.json` | les informations de la dernière version (lues par le logiciel) |
| `SHA256SUMS.txt` | les empreintes des fichiers, pour vérifier qu'ils sont intacts |

## Installer

1. Double-cliquez sur `Jovis-Worship-Studio-Setup-X.Y.Z.exe`.
2. L'installation se fait pour votre compte Windows, **sans droits administrateur**. Elle crée un raccourci sur le
   bureau et dans le menu Démarrer.
3. Le logiciel s'ouvre. Branchez le projecteur ou la télévision, puis choisissez l'écran de projection en bas à gauche.

Vos chants, programmes et réglages sont enregistrés dans votre profil Windows
(`%APPDATA%\Jovis Worship Studio`), séparément du logiciel. **Ni les mises à jour, ni une réinstallation, ni la
désinstallation ne les effacent.**

## Avertissement de Windows (« Windows a protégé votre ordinateur »)

L'installateur n'est pas encore signé par un certificat de signature de code. Au premier lancement, Windows
SmartScreen peut afficher **« Windows a protégé votre ordinateur »**.

Si vous avez téléchargé le fichier depuis **cette page** :

1. cliquez sur **Informations complémentaires** ;
2. vérifiez que l'application indiquée est bien `Jovis-Worship-Studio-Setup-X.Y.Z.exe` ;
3. cliquez sur **Exécuter quand même**.

Sur certains PC, le « Contrôle intelligent des applications » de Windows 11 bloque complètement les programmes non
signés, sans bouton pour continuer. Dans ce cas, contactez-nous (voir « Aide ») avant de modifier un réglage de
sécurité de Windows.

N'installez jamais un fichier `.exe` reçu par un autre chemin (courriel, messagerie, autre site) : téléchargez-le
toujours ici.

### Vérifier le fichier (facultatif)

Dans PowerShell, dans le dossier du téléchargement :

```powershell
Get-FileHash .\Jovis-Worship-Studio-Setup-X.Y.Z.exe -Algorithm SHA256
```

Le résultat doit être identique à la ligne de ce fichier dans `SHA256SUMS.txt`.

## Mettre à jour

**Dans le logiciel** : Réglages → **Mises à jour** → **Rechercher une mise à jour**.

- Le logiciel ne se connecte à Internet **que lorsque vous cliquez sur ce bouton**.
- Si une nouvelle version existe, ses nouveautés s'affichent. Cliquez sur **Télécharger et installer**.
- Le paquet téléchargé est vérifié (empreinte SHA-256 **et** signature de l'éditeur) : un fichier abîmé ou modifié est
  refusé.
- Une **sauvegarde de vos données** est faite automatiquement, le logiciel se ferme, se met à jour et redémarre.
  Un message confirme le passage de l'ancienne à la nouvelle version.
- Si la nouvelle version ne démarre pas correctement, l'ancienne est **remise en place automatiquement**.
- La sauvegarde faite avant la mise à jour reste disponible dans Réglages → Mises à jour.

**Sans Internet sur le PC de l'église** : téléchargez le fichier `Jovis-X.Y.Z.jwupdate` sur un autre ordinateur,
copiez-le sur une clé USB, puis dans le logiciel : Réglages → Mises à jour → **Importer une mise à jour…**

**Installateur complet** : quand une version change le moteur du logiciel, le logiciel l'indique et propose
d'ouvrir cette page. Fermez alors le logiciel et lancez le nouvel installateur `.exe` : vos chants et réglages sont
conservés.

## Aide

- Ouvrez un sujet dans l'onglet **[Issues](https://github.com/worshipstudio/jovis-worship-studio-releases/issues)** de
  ce dépôt : décrivez ce que vous faisiez, ce qui s'est passé, et indiquez la version (affichée en bas de la fenêtre :
  « Version X.Y.Z · Mises à jour »).
- Ne publiez jamais vos chants, vos codes de profil ni de données personnelles dans un sujet.
- Le journal des mises à jour se trouve dans `%APPDATA%\Jovis Worship Studio\mises-a-jour\journal.txt` : il peut
  aider à comprendre un problème de mise à jour.

