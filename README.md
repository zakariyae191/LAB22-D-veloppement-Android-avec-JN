# JNIDemo Lab — Intégration Android JNI & C++

**École :** EMSI | **Auteur :** ZAKARIYAE MHTTAJ

---



## Objectif

Ce laboratoire montre comment construire une application Android (**JNIDemo**) qui communique avec du code C++ natif en utilisant JNI (Java Native Interface).

À la fin de ce lab, vous serez capable de :

- Appeler des fonctions natives depuis Java
- Échanger des données entre Java et C++
- Manipuler des chaînes de caractères et des tableaux via JNI
- Comprendre comment les bibliothèques `.so` sont compilées et chargées

---

## Prérequis

- Android Studio installé
- Android SDK configuré
- NDK (Side by side) installé
- CMake installé

---

## Étape 1 — Création du Projet

J'ai ouvert Android Studio et créé un nouveau projet en sélectionnant le template **Empty Views Activity**. Lors de la configuration, j'ai renseigné le nom du projet `JNIDemo`, choisi Java comme langage, fixé le SDK minimum à l'API 24, et activé le support C++ avec CMake comme système de build. Une fois les paramètres confirmés, Android Studio a généré automatiquement la structure du projet incluant les fichiers CMake et le fichier C++ de base.

<img width="677" height="487" alt="etap1" src="https://github.com/user-attachments/assets/e5f66340-aaf2-4d17-9431-2cc5351c9abb" /> | <img width="683" height="476" alt="etap1p2" src="https://github.com/user-attachments/assets/8c568519-71ee-46c6-8ff7-edf83b466c08" />


---

## Étape 2 — Vérification des Outils SDK

Depuis le menu **Tools → SDK Manager → SDK Tools**, j'ai vérifié que le NDK (Side by side) et CMake étaient bien installés. Ces deux outils sont indispensables pour compiler le code natif C++. Ils n'étaient pas présents par défaut, j'ai donc coché les cases correspondantes et cliqué sur **Apply** pour les installer.

<img width="1053" height="640" alt="image" src="https://github.com/user-attachments/assets/54dc72ef-308a-4c5d-b3cb-3b9ad449e6a8" />

---

## Étape 3 — Comprendre les Composants

Avant de commencer le développement, j'ai pris le temps de comprendre le rôle de chaque composant impliqué dans ce lab :

| Composant | Rôle |
|-----------|------|
| JNI (Java Native Interface) | Pont de communication entre Java et C++ |
| NDK (Native Development Kit) | Compile le code natif C/C++ pour Android |
| CMake | Système de configuration du build natif |
| Bibliothèque `.so` | Fichier binaire natif chargé à l'exécution |

---

## Étape 4 — Configuration Gradle

J'ai ouvert le fichier `app/build.gradle` et vérifié que le bloc de configuration CMake était bien présent. Ce bloc indique à Gradle où se trouve le fichier `CMakeLists.txt` qui sera utilisé pour compiler le code natif lors du build du projet.

*Capture d'écran : fichier build.gradle ouvert avec le bloc CMake visible*

---

## Étape 5 — Configuration CMake

J'ai ouvert et configuré le fichier `CMakeLists.txt` situé dans `src/main/cpp/`. Ce fichier définit le nom de la bibliothèque à produire (`native-lib`), le fichier source C++ à compiler, ainsi que les bibliothèques Android à lier (notamment la bibliothèque de logs). Grâce à cette configuration, le build génère un fichier `.so` qui sera embarqué dans l'APK.

<img width="469" height="333" alt="etape4" src="https://github.com/user-attachments/assets/109d244e-ac54-4969-872d-64562b8ed500" />

---

## Étape 6 — Écriture du Code C++ Natif

J'ai écrit le code natif dans le fichier `native-lib.cpp`. Ce fichier contient quatre fonctions implémentées en C++ et exposées via JNI :

- **helloFromJNI** : retourne un message texte simple depuis C++ vers Java
- **factorial** : calcule la factorielle d'un entier, avec gestion des valeurs négatives et des dépassements
- **reverseString** : prend une chaîne de caractères en entrée et retourne sa version inversée
- **sumArray** : reçoit un tableau d'entiers depuis Java et retourne la somme de ses éléments

Chaque fonction utilise la macro de log Android pour écrire dans Logcat lors de son exécution.

<img width="611" height="700" alt="etape5" src="https://github.com/user-attachments/assets/1e87d365-31b2-436b-84af-9185dafcd247" />

---

## Étape 7 — Intégration Java

Dans le fichier `MainActivity.java`, j'ai effectué deux choses essentielles. D'abord, j'ai ajouté un bloc statique pour charger la bibliothèque native au démarrage de l'application. Ensuite, j'ai déclaré les quatre méthodes avec le mot-clé `native`, ce qui indique au compilateur Java que leur implémentation se trouve dans le code C++. Dans la méthode `onCreate`, j'ai appelé chacune de ces méthodes et affiché leurs résultats dans les composants de l'interface.

<img width="549" height="709" alt="etape6" src="https://github.com/user-attachments/assets/4f9becba-845b-45b6-842b-550b36aae47e" />

---

## Étape 8 — Interface Utilisateur (Layout)

J'ai modifié le fichier `activity_main.xml` pour y ajouter quatre composants `TextView` disposés verticalement. Chaque TextView est associé à un identifiant unique et affiche le résultat d'une des fonctions natives : le message de bienvenue, le résultat de la factorielle, la chaîne inversée et la somme du tableau.

<img width="947" height="697" alt="etape7" src="https://github.com/user-attachments/assets/eaef6f71-480e-46b4-a9ba-d2d459223078" />

---

## Étape 9 — Lancement de l'Application

J'ai lancé l'application en cliquant sur le bouton **Run** d'Android Studio avec un émulateur actif. Après compilation et déploiement, l'application s'est ouverte et a affiché les quatre résultats produits par les fonctions C++ :

- Le message retourné par `helloFromJNI`
- La factorielle de 10
- La chaîne de caractères inversée
- La somme des éléments du tableau

<img width="280" height="594" alt="etape8" src="https://github.com/user-attachments/assets/7b92c38d-eaf3-498d-a75f-7b3458683de5" />

---

## Étape 10 — Débogage avec Logcat

J'ai ouvert l'onglet **Logcat** dans Android Studio et appliqué un filtre sur le tag `JNI_DEMO`. Cela m'a permis de voir en temps réel les messages enregistrés par les fonctions C++ lors de leur exécution, confirmant que chaque appel JNI a bien été reçu et traité côté natif.

<img width="1219" height="548" alt="etap9" src="https://github.com/user-attachments/assets/a4ab8711-6d15-4279-9e01-cb3bd6fe6ead" />

---

## Étape 11 — Tests

J'ai testé les fonctions avec différentes valeurs pour valider la robustesse du code :

| Test | Entrée | Résultat attendu |
|------|--------|-----------------|
| Factorielle normale | 10 | 3628800 |
| Valeur négative | -5 | -1 (erreur gérée) |
| Dépassement de capacité | 20 | -2 (overflow détecté) |
| Chaîne vide | `""` | `""` |
| Tableau vide | `{}` | 0 |

# test2(Valeur négative) 
<img width="284" height="72" alt="test2" src="https://github.com/user-attachments/assets/c109f8d3-0f64-4cf7-8be8-1ca82bff49be" />|
# test3(Dépassement de capacité)
<img width="526" height="71" alt="test3" src="https://github.com/user-attachments/assets/dee412fa-b715-44fe-9836-a3fd3f9a8877" />|
# test4(Chaîne vide)
<img width="259" height="47" alt="test4" src="https://github.com/user-attachments/assets/14f1822e-f926-4988-8305-8dcccfa67067" />|
# test5( Tableau vide)
<img width="265" height="29" alt="test5" src="https://github.com/user-attachments/assets/01e2bc24-1630-4774-8d95-f21ec7ebf3ff" />





---

## Étape 12 — Erreurs Courantes

Durant le développement, j'ai rencontré ou anticipé les erreurs suivantes :

**UnsatisfiedLinkError** : cette erreur survient lorsque le nom de la bibliothèque dans `System.loadLibrary` ne correspond pas au nom déclaré dans `CMakeLists.txt`, ou lorsque la signature de la fonction C++ ne suit pas le format JNI attendu.

**Erreur de compilation C++** : causée par des fichiers d'en-tête manquants. Il faut s'assurer que `jni.h` est bien inclus en tête du fichier `.cpp`.

**Crash sur les chaînes de caractères** : se produit lorsqu'on oublie de libérer la mémoire native après avoir utilisé `GetStringUTFChars`. Chaque acquisition de ressource doit être suivie de sa libération correspondante.

---

## Étape 13 — Extensions Possibles

Pour aller plus loin, voici des fonctionnalités supplémentaires que l'on peut implémenter pour approfondir la maîtrise du JNI :

- Multiplication de matrices entièrement réalisée en C++
- Validation de chaînes de caractères (format email, numéro de téléphone...)
- Benchmark comparatif des performances entre Java et C++ sur des calculs intensifs
- Utilisation de `RegisterNatives` pour un enregistrement dynamique et explicite des méthodes

---

## Étape 14 — Bonnes Pratiques

| Pratique | Explication |
|----------|-------------|
| Minimiser les appels JNI | Chaque franchissement de la frontière Java/C++ a un coût non négligeable |
| Gérer la mémoire correctement | Toujours libérer les ressources acquises via les fonctions `Get*` |
| Réserver les logs au mode debug | Les logs natifs impactent les performances en production |
| Garder l'API propre et limitée | N'exposer côté Java que les fonctions strictement nécessaires |

---

## Conclusion

Ce laboratoire a permis de mettre en pratique les fondamentaux du JNI dans un contexte Android réel. Nous avons vu comment établir la communication entre Java et C++, gérer différents types de données (entiers, chaînes, tableaux), et déboguer le code natif via Logcat. La maîtrise de ces techniques permet d'exploiter les performances du code natif dans des applications Android nécessitant des calculs intensifs ou l'intégration de bibliothèques C/C++ existantes.

---

