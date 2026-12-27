# jun-furniture-lab

A browser-based furniture CAD and woodworking geometry lab, designed for practical work in the workshop.

大工の家具づくりを支援する、依存ライブラリ不要のブラウザCAD実験プロジェクトです。

## Features / 機能

- Parametric side table: dimensions, exploded view, mortise-and-tenon calculations, cut list, stock estimates, material costs.
- Free CAD: add, duplicate, reposition and rotate parts using XYZ coordinates and millimeters.
- Solid geometry: rectangular stock, tapered and angled members, cylinders/ellipses, custom polygon extrusion, center bore, rectangular mortises and notches.
- 3D viewer (WebGL with software rendering fallback), front/side/top views and dimensioned part drawings.
- CSV, JSON, STL and PNG export; JSON import; local browser storage; undo/redo.
- Independent JavaScript geometry kernel, with automated geometry tests.

## Run locally / ローカル実行

No package installation is required. Python 3 is used only to serve the static files.

```sh
python3 -m http.server 8000 --directory dist
```

Open http://localhost:8000/ for the side table tool, or http://localhost:8000/cad.html for free CAD.

## Test / テスト

Node.js 18+:

```sh
node tests/cad-engine.test.mjs
```

Ten geometry assertions cover material volumes, overlapping rectangular cuts, tapered and polygon extrusions, cylindrical bore approximation, rotation, invalid profiles, and bounds.

## Layout / 構成

```text
dist/
  index.html       Parametric table UI
  app.js           Table calculations
  cad.html         Free CAD UI
  cad.mjs          Editor, renderer and export
  cad-engine.mjs   Reusable geometry kernel
  style.css        Common styles
  cad.css          CAD styles
tests/
  cad-engine.test.mjs
```

## Limitations / 注意事項

This is a prototype, not a certified engineering or CNC tool. Mesh geometry uses polygonal approximations for circles and ellipses. Rectangular subtraction is limited to box-shaped parts; general solid Boolean operations, freeform curved surfaces, automatic joinery, collision detection, machining tolerances, structural strength and load capacity are not verified/implemented. The side table mode estimates stock from specified assumptions. STL contains separate part meshes, not a Boolean union. Verify all dimensions, materials and connections before fabrication.

## Roadmap / 今後

- Parametric assembly constraints and automatic joinery
- Collision checks and machining clearance
- Sketch curves and more general solid operations
- Shared geometry engine with other woodworking and framing projects

