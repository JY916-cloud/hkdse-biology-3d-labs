# HKDSE Biology 3D Labs

[Open the chapter menu](https://jy916-cloud.github.io/hkdse-biology-3d-labs/)

- [Chapter 15 · Auxin & phototropism](https://jy916-cloud.github.io/hkdse-biology-3d-labs/ch15.html) — 生長素與向光反應
- [Chapter 16 · Synaptic transmission](https://jy916-cloud.github.io/hkdse-biology-3d-labs/ch16.html) — 突觸傳遞
- [Chapter 17 · Neuromuscular junction](https://jy916-cloud.github.io/hkdse-biology-3d-labs/ch17.html) — 神經肌肉接點

## Using the labs

Open a chapter in a WebGL-enabled browser. Drag the model to rotate it, use the timeline to replay a stage, or select **Voice Guide** to listen. On smaller screens, use **Controls** to show the experiments.

For offline use, download the repository ZIP, extract it and open `index.html`. Each SB-prefixed HTML file also works independently with embedded narration.

## Comparing growth in Chapter 15

[Open 3D Roots & Compare](https://jy916-cloud.github.io/hkdse-biology-3d-labs/roots.html). Choose an organ and condition for **A** and **B**. For example, set the same light direction for a root and a shoot. Drag either specimen to turn both, or focus a specimen and use the arrow keys. Use **Reset view** to face both specimens forwards again.

- **Two roots** compares even illumination with one-sided light. Choose either light direction, darkness, a horizontal start, a moisture gradient or high auxin on both sides.
- **Root vs shoot** shows the different growth responses to the same light. Shoot treatments also include a covered tip, a removed tip, agar and a mica barrier.
- **Gravity** starts both organs horizontally. **Water** reverses the moisture gradient between the two roots.
- The slider controls the same fraction of the growth demonstration on both sides. **Reset** returns to the beginning. Pause, scrub or replay to follow the dots.
- **Dots** and **Arrows** can be toggled separately. Denser pink dots indicate more auxin. The arrows show net movement. The cell sizes, bend angles, dot counts and times are illustrative.

In the standard light comparison, 40 dots are divided between two streams. Even light gives 20 on each side. With one-sided light, 5 follow the lit side and 35 follow the shaded side, including dots crossing the tip towards it. Reversing the light swaps the streams. These counts exaggerate the contrast for visibility. They are not measured auxin ratios.

### How to interpret the model

The one-sided light example follows the supplied Chapter 15 explanation. In this simplified model the shaded side has more auxin, which slows root elongation and promotes shoot elongation. Root responses vary with experimental conditions. Studies of [UV-B exposure](https://pmc.ncbi.nlm.nih.gov/articles/PMC4710705/) and [blue-light signalling](https://doi.org/10.1111/tpj.12298) illustrate why this diagram should be used within the lesson's assumptions.

The gravity example shows differential elongation following [auxin redistribution near the root tip](https://www.nature.com/articles/ncb1316). The moisture example illustrates growth towards water without assigning a lateral auxin gradient, consistent with [research on hydrotropism in the root cortex](https://www.nature.com/articles/nplants201757).

## Guided playback

Choose **Voice Guide**, select Cantonese or English, and press play or pick a section. The recording controls the demonstration. Pausing or seeking holds or changes the scene, and playback speed affects both. Close the guide to return to manual experiments.

In Chapter 15, select the yellow arrow key in the upper left to hide or show auxin flow. The arrows follow the shoot as it bends. Their widths indicate relative movement in the model. Try side lighting, a plain agar block, and a mica barrier.

## Editing the timing

Each standalone lab contains a readable `guideCues` array near the start of its script. Each row gives the English and Cantonese start times in seconds, the experiment, the starting and ending simulation positions (0–1), the highlighted structure or caption, and an optional camera view. Timings are aligned to teaching steps. Keep both time columns in ascending order within each section.
