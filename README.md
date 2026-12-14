# 🎬 Sous-titres dynamiques

**Des sous-titres animés pour tes shorts, en quelques clics, comme les gros créateurs.**

Sous-titres dynamiques est une appli de bureau gratuite pour **Windows** et **Linux** : tu importes ta vidéo, ta voix est transcrite mot par mot, et l'appli ajoute des sous-titres animés, coupe les « euh » et les blancs, ajoute des bruitages, remplace ton fond… puis exporte une vidéo prête pour **TikTok, YouTube Shorts et Instagram Reels**.

> Créé par **Riri** — TikTok [@s4l_riri](https://www.tiktok.com/@s4l_riri) · YouTube [@Riri](https://www.youtube.com/@S4Lriri)

![Écran Texte](docs/screenshots/2-texte.png)

---

## ✨ Fonctionnalités

### 📝 Texte
- **Transcription automatique** de ta voix, mot par mot, via [ElevenLabs](https://elevenlabs.io) (compte gratuit possible)
- **Mode gratuit sans crédits** : colle ton texte, l'appli le cale sur ta voix
- **Synchro au tap** : recale les mots au rythme de ta voix
- Correction mot par mot (texte, début, fin), fusion, découpe, annuler (`Ctrl+Z`)
- ⭐ **Mots clés auto** en couleur et 😎 **emojis auto** animés

### ✂️ Montage
- **Coupe les « euh »**, même ceux que la transcription n'écrit pas, et les mots qui traînent
- **Coupe les blancs** (jump cuts), détectés directement dans le son
- Frise audio cliquable, liste des coupes à écouter ou annuler, aperçu avec les coupes
- 🔊 « Pop » sur les emojis, « whoosh » sur les coupes
- 🎵 Musique de fond : 2 beats générés (libres de droits) ou ta propre musique, qui **baisse automatiquement quand tu parles**

### 💥 VFX
- **Déclencheurs** : « quand je dis *argent* → son *ka-ching* »
- Effet visuel au même moment : 🔍 zoom, ⚡ flash ou 🫨 tremblement
- 10 sons intégrés libres de droits + **import de tes propres sons**

### 🧍 Fond
- **Détourage IA** de ta silhouette, **sans fond vert**
- Nouveau fond : image, flou ou couleur unie
- Sur toute la vidéo ou **seulement la zone de ta cam**

### 🎨 Style
- 6 styles animés (Classique, Karaoké, POP!, Gamer, Minimal, Impact) + **tes styles perso**
- Police, couleurs, taille, position, animation, contour, ombre…
- ✍️ **Texte d'accroche** affiché en grand pendant les premières secondes

### 🎬 Export et plus
- Export **MP4** (H.264) prêt à poster + fichier de sous-titres **.srt**
- 📚 **Historique** de tous tes projets, à rouvrir et retoucher sans repayer la transcription
- 🧭 Guide de démarrage au premier lancement

---

## 📥 Installation

### Windows 10 / 11
1. Télécharge `SousTitresDynamiques.zip` dans les [Releases](../../releases).
2. Dézippe-le et lance `SousTitresDynamiques.exe`.
3. Windows peut afficher **« Windows a protégé votre ordinateur »** : l'appli n'est pas signée (un certificat coûte cher). Clique sur **Informations complémentaires** → **Exécuter quand même**.

L'appli s'ouvre dans sa propre fenêtre (via Edge ou Chrome).

### Linux
1. Télécharge `SousTitresDynamiques-linux.tar.gz` dans les [Releases](../../releases) et extrais-le.
2. Dans un terminal, dans le dossier :
   ```bash
   ./installer.sh
   ```
3. Lance **Sous-titres dynamiques** depuis ton menu d'applications (ou `sous-titres-dynamiques` dans un terminal).

Fonctionne sur x86_64 et ARM (Raspberry Pi 4/5). Chrome, Chromium, Edge ou Brave recommandés ; avec Firefox, l'export sort en WebM.

---

## 🔑 Configurer ElevenLabs (transcription automatique)

La transcription automatique utilise ton propre compte ElevenLabs. Le guide intégré t'accompagne au premier lancement :

1. Crée un compte gratuit sur [elevenlabs.io](https://elevenlabs.io).
2. Va dans **Developers → API Keys** → **Create Key**.
3. Permissions : **Speech to Text** → *Access*, et **User** → *Read* (pour voir tes crédits dans l'appli).
4. Copie la clé (`sk_…`) et colle-la dans l'appli (**Réglages**).

> 💡 La transcription coûte environ **330 crédits par minute** de vidéo. Le plan gratuit d'ElevenLabs offre des crédits chaque mois (de quoi faire plusieurs shorts d'1 minute). Les sorties du plan gratuit ne peuvent pas être utilisées commercialement : vérifie les conditions d'ElevenLabs si tes vidéos sont monétisées.

**Tout le reste est gratuit et sans limite** : l'appli tourne sur ton PC.

---

## 🚀 Utilisation rapide

1. **Importe** ton short (glisse-le dans la fenêtre).
2. **Texte** : clique sur « ✨ Transcrire ma voix », corrige si besoin.
3. **Montage** : coupe les « euh » et les blancs, ajoute une musique.
4. **VFX** : ajoute des sons déclenchés par tes mots.
5. **Fond** : glisse une image pour remplacer ton fond.
6. **Style** : choisis un style et un texte d'accroche.
7. **Export** : crée la vidéo. Elle est enregistrée dans `Vidéos/Sous-titres`.

Raccourcis : `Espace` lecture/pause · `Ctrl+Z` annuler · `←` / `→` mot précédent/suivant.

---

## 🔒 Données et confidentialité

- Ta **clé API**, tes projets et tes sons restent **sur ton PC** :
  - Windows : `%AppData%\SousTitresDynamiques\`
  - Linux : `~/.config/SousTitresDynamiques/`
- Seul le **son** de ta vidéo est envoyé à ElevenLabs quand tu lances une transcription.
- L'appli tourne sur un mini-serveur local (`http://127.0.0.1:17865`) visible uniquement par ton PC.
- Au premier usage, l'appli télécharge les polices (Google Fonts) et, si tu actives le détourage, le modèle d'IA [MediaPipe](https://ai.google.dev/edge/mediapipe) (quelques Mo).
- Un journal est écrit dans `log.txt` (même dossier) pour aider à résoudre les problèmes.

---

## 🛠️ Compiler depuis les sources

Prérequis : [Go](https://go.dev/dl/) 1.24 ou plus récent. Aucune autre dépendance : l'interface (`index.html`) est intégrée au binaire.

```bash
# Windows (.exe sans console)
GOOS=windows GOARCH=amd64 go build -trimpath -ldflags "-H windowsgui -s -w" -o SousTitresDynamiques.exe .

# Linux x86_64
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -ldflags "-s -w" -o sous-titres-dynamiques-x86_64 .

# Linux ARM64
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -trimpath -ldflags "-s -w" -o sous-titres-dynamiques-arm64 .
```

### Structure

| Fichier | Rôle |
|---|---|
| `main.go` | Serveur local : projets, historique, sons, réglages, appels à l'API ElevenLabs, ouverture de la fenêtre |
| `index.html` | Toute l'interface : lecteur, éditeur de mots, coupes, VFX, détourage, rendu des sous-titres et export |
| `linux/installer.sh` | Installation Linux (binaire + entrée dans le menu d'applications) |

### Comment ça marche
- **Transcription** : le son est extrait dans le navigateur (WAV 16 kHz mono), envoyé à l'API Speech-to-Text d'ElevenLabs avec horodatage par mot.
- **Sous-titres, emojis, VFX** : dessinés image par image sur un `<canvas>`.
- **Coupes** : détection de la voix dans le son (énergie par tranches de 10 ms) croisée avec la transcription.
- **Détourage** : MediaPipe Image Segmenter (*selfie segmenter*), exécuté localement.
- **Export** : la vidéo est rejouée et enregistrée avec `MediaRecorder` (MP4 H.264 si le navigateur le permet, sinon WebM). L'export dure donc aussi longtemps que la vidéo.

---

## ⚠️ Limites connues

- Pensée pour les **shorts verticaux** : en 16:9, les sous-titres sont trop grands et l'aperçu est petit.
- L'export se fait **en temps réel** (1 min de vidéo ≈ 1 min d'export) : garde la fenêtre ouverte.
- Vidéos longues : au-delà d'environ 30 minutes, l'envoi pour la transcription est refusé, et les très gros fichiers peuvent saturer la mémoire.
- Le détourage n'est pas parfait comme un vrai fond vert (cheveux fins, mains rapides) : une pièce bien éclairée aide beaucoup.
- Un mot qu'ElevenLabs n'écrit pas ne peut pas déclencher de VFX.

---

## 🤝 Contribuer

Les idées et les signalements de bugs sont les bienvenus dans les [Issues](../../issues). Pour un bug, joins si possible une capture et le contenu de `log.txt`.

## 📄 Licence

Tout droit réserver S4Lriri
