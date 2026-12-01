<p align="center"><img src="assets/screenshots/cover.png" alt="Polydock"></p>

# Bêta de Polydock

**Ta bibliothèque de fichiers 3D auto-hébergée, avec un atelier de peinture multicolore.**

_In English: [README.md](README.md)._

Polydock se branche sur le dossier (ou le partage NAS, ou le bucket S3) où sont déjà tes STL,
3MF, OBJ et STEP, sans jamais les déplacer ni les modifier, et en fait une bibliothèque avec
recherche, tags, collections, vignettes et visionneuse 3D. Tu peux peindre un modèle pour
l'impression multimatière (AMS, MMU, changeur d'outils) dans le navigateur, garder plusieurs
schémas de couleurs par fichier, et l'ouvrir dans OrcaSlicer, Bambu Studio ou PrusaSlicer en
un clic.

Ce dépôt accueille la **bêta** : les guides d'installation, et l'endroit où signaler ce qui
coince. Merci de l'essayer.

## Captures

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/library-dark.png">
    <img src="assets/screenshots/library.png" alt="La bibliothèque">
  </picture>
</p>

| L'atelier de peinture | Envoi au slicer |
| --- | --- |
| <img src="assets/screenshots/workshop.png" alt="L'atelier de peinture"> | <img src="assets/screenshots/send-to-slicer.png" alt="Envoi au slicer"> |

## Installer

**Sans Docker :** l'application de bureau s'installe comme un logiciel ordinaire sur Windows,
macOS et Linux. Télécharge-la dans les
[releases](https://github.com/HagridLeVrai/polydock-beta/releases) et suis le
[guide de l'application](docs/install-desktop.fr.md) : les installateurs ne sont pas encore
signés, et le guide explique comment les ouvrir.

**Avec Docker**, sur un NAS ou un serveur : un seul conteneur, pour amd64 et arm64 :

```sh
docker run -d --name polydock -p 3000:3000 \
  -v /chemin/vers/tes/modeles:/library:ro \
  -v polydock-data:/data \
  ghcr.io/hagridlevrai/polydock:beta
```

Puis ouvre `http://<adresse de la machine>:3000`.

- [Guide d'installation](docs/install.fr.md) : Docker Compose, Synology, Unraid, stockage S3,
  HTTPS, mises à jour, sauvegardes, dépannage.
- [`deploy/docker-compose.yml`](deploy/docker-compose.yml) et le
  [modèle Unraid](deploy/unraid/polydock.xml).
- [Référence de configuration](docs/configuration.md) et
  [comment les fichiers deviennent des modèles](docs/how-files-become-models.md) (en anglais).

Pour mettre à jour : `docker compose pull && docker compose up -d`. Les corrections sortent en
nouvelles versions bêta sous le même tag `:beta`.

## Nouveautés de la version 1

- **Découpe** : coupe un modèle en pièces, assemblées par des tenons, des clips ou des
  goujons. La découpe automatique le fait tenir sur ton plateau, quitte à répartir les pièces
  sur plusieurs plateaux. Valide la découpe pour déplacer les pièces à la main.
- **Modifier un modèle** : texte, logos et formes en relief ou gravés, réparation et
  simplification du maillage, socles et trous d'aimants, pièces prises dans d'autres modèles.
- **Peinture par couche**, et sans AMS, les changements de couleur planifiés par hauteur.
- **Original / Modifié** sur la fiche d'un modèle : la version modifiée s'affiche telle
  qu'elle sera imprimée, en pièces.
- **Imprimer** : vérifications avant l'impression, tes bobines et un journal des impressions.
- **Bibliothèque** : doublons repérés, tags suggérés, recherche par image, archives ZIP, 7z
  et RAR lues sans les extraire, rendu par matière (PLA, soie, résine…) et visionneuse à
  intégrer sur ton site.
- **Plusieurs comptes** avec des rôles, liens de partage, connexion unique (OIDC), clés d'API
  et outil en ligne de commande.
- Un bouton **Donner mon avis** dans l'application.

## Quoi essayer

1. **Brancher ta collection.** Installe, crée ton compte, vérifie dans **Paramètres >
   Bibliothèques** que tes modèles sont comptés. Parcours, cherche, tague ; corrige un modèle
   mal regroupé (fusionner deux modèles, déplacer un fichier) ; importe un ZIP de Printables
   ou MakerWorld.
2. **Préparer un print multicolore.** Ouvre un modèle dans l'atelier, peins-le avec tes
   filaments, enregistre le schéma, choisis ton imprimante, envoie-le au slicer et imprime-le.
3. **Découper un modèle trop grand** pour ton plateau, avec la découpe automatique, puis
   l'envoyer au slicer et assembler les pièces.
4. **Le retrouver quelques jours plus tard**, et le renvoyer au slicer avec le même schéma.

## Signaler un problème ou une idée

[Ouvre une issue](https://github.com/HagridLeVrai/polydock-beta/issues/new/choose). Pour un
bug, donne la version (**Paramètres > À propos**), ta machine et ton navigateur, ce que tu as
fait, et les journaux (`docker logs polydock`, ou **Fichier > Afficher le journal** dans
l'application de bureau). En français ou en anglais.

Après une semaine d'utilisation, puis à la fin, remplis le
[questionnaire de retour](https://tally.so/r/0VOEoN), environ cinq minutes. Il est aussi
dans l'application : **Donner mon avis**, en bas du menu.

## Limites connues

- **Couleurs dans le slicer** : OrcaSlicer (2.5 et plus) reçoit les couleurs des filaments.
  Bambu Studio et PrusaSlicer reçoivent la peinture, mais les couleurs se règlent à la main.
- **PrusaSlicer** ne s'ouvre pas depuis un lien : le 3MF se télécharge.
- **Les fichiers STEP** ont une vue 3D, une vignette et partent au slicer, mais ne se peignent
  pas encore. Au-delà de 256 Mo, ils sont seulement listés.
- **Les bibliothèques S3** sont en lecture seule, rescannées toutes les heures.
- Avec le dossier des modèles en lecture seule (`:ro`, conseillé), supprimer dans Polydock
  masque seulement les fichiers.

## À propos

Polydock est publié sous Business Source License 1.1 (code source ouvert à la lecture), développé
par une seule personne avec l'aide d'outils d'IA ; son code source sera publié à la sortie publique.
Tu peux l'utiliser gratuitement, y compris pour ton activité pro ; seuls la revente et l'hébergement
pour d'autres personnes sont réservés. Chaque version passe sous AGPL v3 quatre ans après sa sortie. Une version hébergée
payante viendra peut-être, pour qui préfère ne pas gérer de serveur. « Polydock » est une
marque de son auteur.
