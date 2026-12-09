# Échiquier Automatique (Automated Chessboard) ♟️🤖

`[Work in Progress]` — Projet personnel de conception d'un plateau d'échecs autonome capable de détecter les coups joués et de déplacer physiquement les pièces adverses (contre une IA ou un joueur à distance).

---

### 🎯 Objectifs du projet
- **Détection de position :** Identification automatique de l'état de l'échiquier (matrice de capteurs à effet Hall / capteurs Reed sous les 64 cases).
- **Déplacement mécanique :** Système de guidage 2 axes (architecture CoreXY ou cartésienne) entraîné par moteurs pas-à-pas avec électroaimant pour déplacer les pièces aimantées sous le plateau.
- **Intelligence & Connectivité :** Intégration d'un moteur d'échecs (Stockfish) et communication sans fil (Wi-Fi / BLE) pour jouer en ligne ou contre l'ordinateur.

---

### 🛠️ Architecture technique envisagée
- **Microcontrôleur :** ESP32 / STM32 (C / C++)
- **Actionneurs :** Moteurs pas-à-pas + drivers (A4988 / TMC2209), électroaimant piloté par MOSFET
- **Capteurs :** Matrice de capteurs magnétiques multiplexés
- **Logiciel :** Parsing des coups (notation algébrique), calcul de trajectoires (évitement des pièces sur le plateau) et interface avec moteur d'échecs

---

### 📋 Feuille de route
- [ ] Modélisation mécanique du châssis et du système XY
- [ ] Routage du circuit de détection (matrice 8×8)
- [ ] Développement du firmware embarqué (pilotage moteurs et lecture capteurs)
- [ ] Algorithme de calcul de trajectoires et intégration Stockfish
