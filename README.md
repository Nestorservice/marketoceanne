# Market — courses et stock du foyer

Application mobile React Native pour explorer la gestion des courses à la maison : espace foyer, plats, ingrédients en stock, génération et consultation de listes de courses. Le code comprend aussi des écrans de connexion et d’historique.

## Repères

- `index.js` enregistre `src/App.js`, le point d’entrée mobile.
- `src/Navigation.tsx` relie les écrans sous `src/screens/`.
- `android/` et `ios/` contiennent les projets natifs ; Firebase et Google Sign-In sont utilisés par l’application.

## Développement

Préparez l’[environnement React Native](https://reactnative.dev/docs/set-up-your-environment) et utilisez un projet Firebase de test à vous. Installez les dépendances avec `npm ci`, démarrez Metro avec `npm start`, puis utilisez `npm run android` ou `npm run ios` dans un autre terminal. iOS nécessite macOS, Xcode et CocoaPods. Ces commandes proviennent de `package.json` ; le parcours complet n’a pas été validé ici.
