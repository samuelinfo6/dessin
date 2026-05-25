<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Dessin CSS Pur sur Mobile</title>
  
  <style>
    /* Reset et centrage parfait sur l'écran du téléphone */
    body {
      margin: 0;
      padding: 0;
      background-color: #0d0116;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      overflow: hidden;
    }

    /* Le cadre du dessin : s'adapte dynamiquement à l'écran du mobile */
    .canvas {
      position: relative;
      width: 90vmin; /* Utilise 90% de la plus petite dimension de l'écran */
      height: 90vmin;
      background: linear-gradient(to bottom, #11001c 0%, #390050 50%, #e1007a 100%);
      border-radius: 15px;
      overflow: hidden;
      box-shadow: 0 15px 35px rgba(0, 0, 0, 0.8);
    }

    /* Le Soleil couchant avec effet de lignes (Trigonométrie visuelle) */
    .soleil {
      position: absolute;
      top: 15%;
      left: 50%;
      transform: translateX(-50%);
      width: 50%;
      height: 50%;
      border-radius: 50%;
      /* Un dégradé linéaire avec des bandes transparentes pour créer les lignes rétro */
      background: linear-gradient(
        to bottom,
        #fbe300 0%, #ff6c00 40%,
        transparent 40%, transparent 45%,
        #ff6c00 45%, #ff1f5a 70%,
        transparent 70%, transparent 76%,
        #ff1f5a 76%, #b9006e 100%
      );
      box-shadow: 0 0 40px #ff6c00;
    }

    /* Les montagnes en arrière-plan (Superposition de triangles déformés) */
    .montagne {
      position: absolute;
      bottom: 30%;
      width: 0;
      height: 0;
      border-left: 30vmin solid transparent;
      border-right: 30vmin solid transparent;
      border-bottom: 25vmin solid #210038;
      opacity: 0.9;
    }
    .montagne.gauche { left: -10vmin; }
    .montagne.droite { 
      right: -10vmin; 
      border-bottom: 20vmin solid #17002b;
      bottom: 28%;
    }

    /* La mer / Le sol en perspective (Le fameux effet de grille 3D) */
    .sol {
      position: absolute;
      bottom: 0;
      width: 100%;
      height: 35%;
      background: #05000c;
      /* On crée une grille mathématique avec des dégradés croisés */
      background-image: 
        linear-gradient(to right, rgba(0, 210, 255, 0.3) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(0, 210, 255, 0.3) 1px, transparent 1px);
      background-size: 4vmin 4vmin;
      /* On incline le sol pour simuler la fuite vers l'horizon en 3D */
      transform: perspective(100px) rotateX(60deg);
      transform-origin: top center;
      box-shadow: inset 0 20px 30px #e1007a;
    }

    /* Une petite ligne d'horizon lumineuse pour séparer le ciel du sol */
    .horizon {
      position: absolute;
      bottom: 35%;
      width: 100%;
      height: 2px;
      background: linear-gradient(to right, transparent, #00d2ff, #e1007a, #00d2ff, transparent);
      box-shadow: 0 0 10px #00d2ff;
    }
  </style>
</head>
<body>

  <div class="canvas">
    <div class="soleil"></div>
    <div class="montagne gauche"></div>
    <div class="montagne droite"></div>
    <div class="sol"></div>
    <div class="horizon"></div>
  </div>

</body>
</html>
