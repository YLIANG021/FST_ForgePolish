# FST ForgePolish

FST ForgePolish is a fast cleanup tool for hard-surface artists: smooth messy remeshes, keep sharp forms intact, and get your model bevel-ready in minutes.

• ✨ Clean. Polish. Keep the edges sharp.

• 🧼 Fix bumpy hard-surface meshes

• 🛡️ Preserve volume while smoothing

• ✂️ Polish Face Sets, selections, and edge chains

• 🖌️ Brush local polish directly in the viewport

## Multi-Language Support

English, 简体中文, 繁體中文, Deutsch, Espanol, Francais, Italiano, 日本語, 한국어, Polski, Portugues, Русский, Tieng Viet.

## Location

Open the **3D Viewport**, press `N` to open the sidebar, then switch to the **Edit** tab.

## Polish with Face Sets

Face Sets give ForgePolish stronger boundary control, allowing you to divide a messy hard-surface mesh into protected regions without destructively splitting it.

- ① **Select Separator Edges**: In Edit Mode, manually select the edges you want to use as separators, or use **Select Edges for Face Sets** for faster selection. Separator edges can be found by **Angle**, **Sharp Edges**, **UV Seams**, **Bevel Weight**, or **Material Boundaries**.

- ② **Create and Inspect Face Sets**: After selecting the edges, click **Create Face Sets from Edges** to divide the mesh into separate Face Set regions using flood fill. When needed, click **Show Face Sets** to temporarily switch to Sculpt Mode and inspect the result.

- ③ **Polish the Model**: Click **Polish** to begin processing the model. The polishing target automatically follows the current selection: select faces, edges, or vertices to polish only that selection; leave nothing selected to polish the entire mesh. To polish the whole mesh, clear the edge selection after creating the Face Sets.

<img width="700" height="400" alt="smooth" src="https://github.com/user-attachments/assets/26dec3fa-2a67-43f1-bc13-cf94ddade032" />



## Automatic Selection Detection

ForgePolish reads the current mesh context directly. Select the area you want to clean up, then click **Polish**.

- **Face Selection**: Polishes the selected face region.
- **Edge Selection**: Smooths along the edge flow and refines selected edge chains.
- **Vertex Selection**: Polishes only the selected vertices.
- **Nothing Selected**: Polishes the entire mesh.

<img width="800" height="500" alt="部分选择" src="https://github.com/user-attachments/assets/3f5425c9-dede-4656-9937-115643fde7c7" />

No manual selection mode switching is required. The tool automatically determines the polishing target from the current Edit Mode selection.

## Edge Polishing

When the current Edit Mode selection is edges, **Polish** relaxes the selected edges along their own flow instead of treating them as a face region.

The tool also strictly respects masked vertices, locked endpoints, and corner protection.

<img width="800" height="500" alt="smooth2" src="https://github.com/user-attachments/assets/f769dbe3-74cf-4593-b388-5eef8bc4f340" />

## Polish Brush

The Polish Brush lets you apply local polishing directly in the viewport without repeatedly running the full mesh operation.

- **F**: Adjust brush size.
- **Shift+F**: Adjust brush hardness.
- **Right Mouse Button or Esc**: Exit brush mode.

<img width="800" height="500" alt="笔刷" src="https://github.com/user-attachments/assets/369ba520-fe1a-4687-adb1-405e4d51eda5" />

## Polish Modes

- **Standard HC Mode**: Smooths the surface while using HC correction to reduce volume loss. This is the default choice for controlled cleanup.
- **Tension First**: Prioritizes tension reduction for a tighter, sharper polished result, with more noticeable surface shrinkage.

## Parameters

- **Polish Strength**: Shared strength control for face, edge, and brush polishing.
- **Corner Lock**: Protects sharp boundary corners. Set it to `0` to disable corner protection.
- **Advanced**: Reveals lower-level tuning controls.
- **Inner Smooth / Preserve**: Controls smoothing and volume preservation inside Face Set regions.
- **Boundary Smooth / Preserve**: Controls smoothing and volume preservation along Face Set boundaries.
- **Size**: Brush radius.
- **Hardness**: Brush falloff hardness.

## License

GNU General Public License v3.0
