# Méga Interface — prototype Geode

Ce dossier contient le **premier squelette du mod** :
- hook sur `PauseLayer::customSetup()`;
- ajout du bouton `MÉGA INTERFACE` dans le menu Pause;
- ouverture d'une fenêtre de prototype au clic.

## Cible
- Geometry Dash 2.2091
- Geode 6.0.0 ou version compatible
- Android arm64 (à compiler avec le SDK Android Geode)

## Compilation Android

La compilation se fait normalement sur un ordinateur avec le SDK Android/NDK installé :

```bash
geode sdk install-binaries -p android64
geode build -p android64
```

Le paquet `.geode` généré se trouve dans `build-android64/`.
Pour l'installer, copie-le dans le dossier `geode/mods` du launcher Geode Android, puis redémarre le jeu.

## Important
Ce prototype **n'est pas encore le catalogue complet** et n'a pas été compilé/testé dans cette session.
Les compteurs et les aperçus réels des objets ne sont pas encore implémentés. La prochaine étape sera
de construire l'interface en dossiers et d'énumérer les objets réellement présents dans le niveau.
