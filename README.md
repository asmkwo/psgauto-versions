# PSG Auto : installation

PSG Auto analyse les polysomnographies Somté et rédige le compte rendu. Tout se passe sur votre
ordinateur : aucune donnée d'examen n'est envoyée sur internet.

**Télécharger la dernière version :** ouvrez la page
[Dernière version](https://github.com/asmkwo/psgauto-versions/releases/latest), puis, en bas de la page,
dans « Assets », cliquez sur le fichier qui correspond à votre ordinateur :

| Ordinateur | Fichier |
|---|---|
| Mac récent (puce Apple M1, M2, M3, M4…) | `PSG-Auto-mac-arm64.zip` |
| Mac ancien (processeur Intel) | `PSG-Auto-mac-x64.zip` |
| PC Windows 10 ou 11 | `PSG-Auto-windows-x64.zip` |

Pour savoir quel Mac vous avez : menu Pomme  > « À propos de ce Mac », ligne « Puce » ou « Processeur ».

## Sur Mac

1. Ouvrez le fichier téléchargé (double-clic) : l'application « PSG Auto » apparaît.
2. **Glissez « PSG Auto » dans le dossier Applications** (dans le Finder, colonne de gauche).
   C'est indispensable pour que les mises à jour fonctionnent.
3. Double-cliquez sur PSG Auto dans Applications. La première fois, le Mac affiche
   « Apple n'a pas pu confirmer… » : cliquez sur **Terminé** (ou OK).
4. Ouvrez **Réglages Système > Confidentialité et sécurité**, descendez jusqu'au message sur « PSG Auto »
   et cliquez sur **Ouvrir quand même**, puis confirmez avec votre mot de passe.
   Cette étape n'est à faire qu'une fois.

## Sur Windows

1. Faites un clic droit sur le fichier téléchargé > **Extraire tout…** et choisissez le dossier
   **Documents** (pas « Program Files »). Un dossier « PSG Auto » est créé.
2. Ouvrez ce dossier et double-cliquez sur **PSG Auto.exe**.
   Astuce : clic droit sur PSG Auto.exe > « Envoyer vers » > « Bureau (créer un raccourci) ».
3. La première fois, Windows peut afficher « Windows a protégé votre ordinateur » :
   cliquez sur **Informations complémentaires**, puis **Exécuter quand même**.

## Ajouter des examens

Cliquez sur **Importer des examens**, puis choisissez les fichiers reçus (zip de transfert, export Somté
« …_BP.SLP.zip ») ou un dossier (clé USB, dossier de patients). Vous pouvez aussi **glisser** les fichiers sur
la fenêtre. PSG Auto retrouve les enregistrements quel que soit leur rangement, même dans un zip contenu
dans un autre, et les copie dans sa base (dossier `Documents/PSG Auto/Examens`), un dossier par patient et
par nuit. Les fichiers d'origine ne sont pas modifiés, et un examen déjà importé n'est pas copié deux fois.
Les PDF de compte rendu joints à un transfert sont rangés avec l'examen correspondant.

Si vos examens sont déjà rangés dans un dossier, vous pouvez aussi l'utiliser directement :
**Changer de dossier** (ou « Utiliser un dossier d'examens existant » au premier lancement).

## Mises à jour

Quand une nouvelle version est publiée, PSG Auto l'annonce au lancement (« Nouvelle version
disponible »). Cliquez sur **Mettre à jour** : l'application télécharge la nouvelle version, se ferme et se
relance toute seule. Rien ne s'installe sans votre clic, et **vos examens, comptes rendus, notes et
votre modèle de compte rendu ne sont jamais modifiés** par une mise à jour.

Vous pouvez aussi cliquer à tout moment sur le numéro de version, en haut à gauche, pour vérifier.

## En cas de problème

PSG Auto tient un journal :
- Mac : `Bibliothèque/Logs/PSG Auto.log` dans votre dossier personnel ;
- Windows : `%LOCALAPPDATA%\PSG Auto\psgauto.log`.

Envoyez ce fichier à la personne qui vous a fourni PSG Auto.
