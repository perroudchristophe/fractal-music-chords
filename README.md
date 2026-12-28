# Fractale

[Ouvrir Fractale / Launch Fractale](https://perroudchristophe.github.io/fractal-music-chords/) · [Français](#français) · [English](#english)

## Français

**Quel accord jouer après Cm ?** Fractale permet d’écouter plusieurs réponses, de les essayer sur le manche de la guitare et de les assembler dans une progression exportable en MIDI.

Ce projet a été **vibe codé avec ChatGPT et Codex**. Les fonctionnalités ont été développées au fil des échanges, à partir d’exemples musicaux et d’essais à la guitare. L’application fonctionne entièrement dans le navigateur, sans compte ni appel à une IA.

> Fractale est un outil indépendant d’exploration de la théorie musicale. Il s’appuie sur les principes établis de l’harmonie fonctionnelle, des emprunts modaux et des substitutions d’accords. Fractale n’est affilié à aucun éditeur de ressources pédagogiques musicales et ne bénéficie de l’approbation d’aucun d’entre eux.

### Licence

© 2026 Christophe Perroud · [Licence non commerciale de Fractale](./LICENSE)

Le code est consultable, modifiable et partageable gratuitement à des fins non commerciales, sous les conditions de la licence. La revente de l’application, y compris d’une version modifiée, et la monétisation de son accès nécessitent une autorisation écrite préalable.

**Tu peux vendre ta musique.** Tu peux utiliser Fractale pour des projets professionnels, y compris pour des clients, et commercialiser tes compositions, enregistrements et exports MIDI sans redevance ni obligation de citer Fractale. Les droits des tiers restent applicables.

### Premier essai en do mineur

1. Garde **Cm** au centre et sélectionne **Triades** en haut.
2. Clique sur le nom d’un mode pour écouter sa gamme et lire sa fiche. Clique ensuite sur un accord de la ligne pour l’entendre.
3. Dans le panneau de droite, utilise le bouton **▶ Cm → …** pour écouter l’enchaînement. Compare ces trois chemins.

| Mode de do | Enchaînement | À écouter |
| --- | --- | --- |
| Dorien | Cm → Dm | Le la naturel de Dm fait ressortir la sixte majeure. |
| Phrygien | Cm → B♭m | Le ré♭ de B♭m fait entendre la seconde mineure de do. |
| Éolien | Cm → Fm | Le la♭ de Fm donne sa couleur mineure au IV. |

Double-clique sur un accord ou choisis **Explorer ↗** pour en faire le nouveau centre. La flèche en haut à gauche revient au centre précédent. Fais glisser la carte pour la déplacer et utilise la molette ou les boutons **− / +** pour zoomer.

### Modes et guitare

Les **21 modes** sont regroupés en trois familles de sept, issues de la gamme majeure, du mineur harmonique et du mineur mélodique. Le mineur mélodique suit la convention jazz, avec les mêmes notes à la montée et à la descente.

- **Accords auto** adapte l’harmonisation à l’accord central. **Triades** et **Septièmes** permettent d’imposer le nombre de notes.
- **Voir gamme** affiche trois notes par corde (3NPS). Pars de la tonique verte sur la corde grave, en bas du dessin. Lis chaque corde de gauche à droite, puis passe à la ligne au-dessus. Le motif est décalé d’une octave si nécessaire pour éviter les cordes à vide.
- **Voir accord** montre les notes de l’accord de la case 0 à la case 12. Ce sont les positions disponibles, pas un doigté à jouer en entier.
- Le menu **Guitare** propose les accordages standard, Drop D, Drop C et sept cordes en si standard.

### Substitutions et résolutions

| Pour essayer… | Dans Fractale |
| --- | --- |
| La relative | Depuis C, écoute Am. Depuis Cm, écoute E♭. |
| Une substitution diatonique | En do majeur, compare C, Em et Am. Em conserve mi et sol, Am conserve do et mi. |
| Une substitution tritonique | Sélectionne G7, puis compare **V · G7** et **Triton · D♭7** vers Cmaj7 ou Cm7. |
| Une autre fin de phrase | Dans **Résolutions**, compare les départs V7, vii°, viiø7 et vii°7 vers I, i, iii ou vi. |

Essaie aussi les médiantes chromatiques, les accords pivots et les cadences jazz. **Les notes communes sont des pistes.** Garde la mélodie en tête et écoute l’effet de chaque changement de basse.

### Composer et exporter

Ajoute un accord avec **+**, ou une suite avec **+ Cadence**. Clique sur un accord de la progression pour le réécouter et accéder aux remplacements. **Annuler** revient sur la dernière modification.

Choisis le piano électrique, le piano feutré ou la guitare nylon. Règle le tempo et la durée de chaque accord (1, 2 ou 4 temps), puis clique sur **Lire**. **↓ MIDI** exporte les notes et le tempo dans un fichier `.mid`. Dans REAPER, importe le fichier sur une piste et charge l’instrument virtuel de ton choix.

La progression est conservée localement si le navigateur autorise le stockage. Elle ne se synchronise pas entre appareils.

### Utilisation hors ligne et développement

Télécharge [Fractale.html](./Fractale.html) avec le bouton de téléchargement de GitHub, puis ouvre le fichier dans un navigateur récent. Aucun serveur, paquet ou outil de compilation n’est requis.

Le HTML, le CSS et le JavaScript sont réunis dans ce fichier. Les diagrammes utilisent SVG et le son est synthétisé avec la Web Audio API. [index.html](./index.html) redirige vers l’application. Chaque push sur `main` déclenche le [déploiement GitHub Pages](./.github/workflows/static.yml).

---

## English

**What chord could come after Cm?** Fractale lets you hear several answers, try them on a guitar fretboard and turn them into a progression you can export as MIDI.

This project was **vibe coded with ChatGPT and Codex**. Musical examples and guitar practice shaped the app through successive rounds of conversation and testing. It runs entirely in your browser without an account or an AI service.

> Fractale is an independently developed music theory exploration tool based on established principles of functional harmony, modal interchange and chord substitution. It is not affiliated with or endorsed by any third-party music education publisher.

The interface is in French. The guide below uses the labels you’ll see on screen.

### License

© 2026 Christophe Perroud · [Fractale Noncommercial Software License](./LICENSE)

You may study, modify and share the source code free of charge for noncommercial purposes under the license terms. Selling the app, including modified versions, or monetizing access requires prior written permission.

**You can sell your music.** You may use Fractale for professional projects, including client work, and sell your compositions, recordings and MIDI exports without royalties or credit to Fractale. Third-party rights still apply.

### Start in C minor

1. Keep **Cm** at the center and select **Triades** at the top.
2. Click a mode name to hear its scale and read its description. Click a chord in that row to hear it on its own.
3. In the side panel, use **▶ Cm → …** to hear the transition. Compare these three paths.

| C mode | Progression | Listen for |
| --- | --- | --- |
| Dorian · Dorien | Cm → Dm | The A natural in Dm brings out the major sixth. |
| Phrygian · Phrygien | Cm → B♭m | The D♭ in B♭m brings out the minor second above C. |
| Aeolian · Éolien | Cm → Fm | The A♭ in Fm gives the four chord its minor quality. |

Double-click a chord or choose **Explorer ↗** to make it the new center. The top-left arrow takes you back to the previous center. Drag the map to pan and use the mouse wheel or **− / +** to zoom.

### Modes and guitar

The **21 modes** come from three scale families with seven modes each. These are major, harmonic minor and melodic minor. Melodic minor follows the jazz convention of using the same notes ascending and descending.

- **Accords auto** adapts the harmony to the central chord. Choose **Triades** for triads or **Septièmes** for seventh chords.
- **Voir gamme** shows three notes per string (3NPS). Start on the green root on the lowest string at the bottom of the diagram. Read each string from left to right, then move up one row. The pattern shifts up an octave when needed to keep all notes fretted.
- **Voir accord** shows the available chord tones from the open strings through fret 12. Pick a playable voicing from those positions.
- The **Guitare** menu supports standard tuning, Drop D, Drop C and seven-string B standard.

### Substitutions and resolutions

| To explore… | Try this |
| --- | --- |
| Relative major or minor | From C, listen to Am. From Cm, listen to E♭. |
| Diatonic substitution | In C major, compare C, Em and Am. Em retains E and G, while Am retains C and E. |
| Tritone substitution | Select G7 and compare **V · G7** with **Triton · D♭7**, both resolving to Cmaj7 or Cm7. |
| Alternative endings | Under **Résolutions**, compare V7, vii°, viiø7 and vii°7 moving to I, i, iii or vi. |

You can also explore chromatic mediants, pivot chords and jazz cadences. **Common tones are a starting point.** Keep the melody in mind and listen to how each bass movement changes the phrase.

### Compose and export

Use **+** to add a chord or **+ Cadence** to add a sequence. Click a chord in the progression to hear it again and explore replacements. **Annuler** undoes the last edit.

Choose electric piano, felt piano or nylon-string guitar. Set the tempo and duration per chord (1, 2 or 4 beats), then click **Lire** to play. **↓ MIDI** exports the notes and tempo as a `.mid` file. In REAPER, import the file onto a track and load a virtual instrument of your choice.

The progression is saved locally when browser storage is available. It does not sync across devices.

### Offline use and development

Download [Fractale.html](./Fractale.html) using GitHub’s download button and open it in a modern browser. No server, dependencies or build step are required.

The file contains all HTML, CSS and JavaScript. Diagrams use SVG and audio is synthesized with the Web Audio API. [index.html](./index.html) redirects to the app. Each push to `main` triggers the [GitHub Pages deployment](./.github/workflows/static.yml).
