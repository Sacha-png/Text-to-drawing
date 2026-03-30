🎯 Objectif Projet : Robot Text-to-Drawing
🧠 Contexte

Le projet consiste à concevoir un robot capable de transformer une entrée utilisateur (texte ou image) en un dessin physique réalisé automatiquement.
L’objectif est de combiner intelligence artificielle et robotique pour créer une machine capable d’interprétation visuelle et de reproduction artistique.

🚀 Objectif principal

Développer un système capable de :

Recevoir une entrée utilisateur (texte ou image)
Générer une représentation graphique (dessin)
Traduire ce dessin en instructions exploitables par un robot
Dessiner physiquement sur un support (papier, tableau, etc.)
📥 Inputs attendus
Texte (text-to-drawing)
Exemple : "dessine une maison avec un arbre et un soleil"
Le système doit interpréter et générer un dessin cohérent
Image (image-to-drawing)
Simplification / vectorisation de l’image
Extraction des contours et formes principales
📤 Outputs attendus
Instructions de dessin (coordonnées, trajectoires, traits)
Dessin physique exécuté par le robot
Optionnel : aperçu numérique avant exécution
⚙️ Fonctionnalités clés
Génération d’images à partir de texte (IA générative)
Conversion image → lignes exploitables (vectorisation)
Planification de trajectoire (optimisation des mouvements du robot)
Interface simple pour input utilisateur
Simulation ou preview du dessin

🧩 Architecture (haut niveau)
Module IA
Text → image
Image → simplification (line art)
Module de traitement graphique
Vectorisation (SVG / lignes)
Nettoyage et simplification
Module de conversion
Traduction en instructions robot (ex: G-code)
Module robotique
Exécution des mouvements
Contrôle des axes et du stylo
🛠️ Contraintes
Le hardware sera défini ultérieurement
Le système doit être adaptable à différents types de robots (bras, plotter…)
Temps de génération raisonnable
Précision du dessin

📈 Critères de succès
Le robot produit un dessin reconnaissable à partir du texte
Bonne correspondance entre input et output
Trajectoires fluides et optimisées
Système modulaire et évolutif

🔮 Extensions possibles
Styles artistiques (cartoon, réaliste, minimaliste)
Couleurs multiples
Apprentissage du style utilisateur
Dessin collaboratif en temps réel