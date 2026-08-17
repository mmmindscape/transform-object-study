# Transform Object Study

Transform Object Study is a Codex Skill for turning photographs of manufactured objects and buildings into original, non-perspectival paper-based studies.

Instead of treating the image as a window into a coherent three-dimensional scene, the Skill presents one intact, recognizable subject directly on the sheet. It preserves topology and identity while neutralizing convergence, spatial recession, foreshortening, deep occlusion, modeled lighting, and cast shadows. Important parts may use quietly incompatible local viewpoints, but they remain connected and are never unfolded into diagrams.

The result favors prominent contours, simplified structural rhythms, handmade color fields, visible pencil or dry-media marks, and adaptable paper surfaces.

## Features

- Preserves the subject's identity, principal boundaries, component count, and attachments
- Flattens pictorial depth without unfolding the subject into separate faces
- Rejects coherent perspective, isometric, axonometric, CAD, and product-rendering geometry
- Supports buildings, furniture, vehicles, appliances, containers, tools, and other manufactured objects
- Uses a two-stage workflow: diagnostic structure first, frozen material treatment second
- Simplifies repeated windows, slats, ribs, panels, and fixtures into calm visual rhythms
- Selects an object-led canvas ratio and asymmetrical composition
- Supports multiple restrained color-and-paper systems without defaulting to yellowed paper
- Forbids gradients, highlights, cast shadows, glossy rendering, and digitally smooth fills

## Installation

Install globally with the Skills CLI:

```bash
npx skills add mmmindscape/transform-object-study -g -y
```

Or clone it manually into your Codex Skills directory:

```bash
git clone https://github.com/mmmindscape/transform-object-study.git \
  ~/.codex/skills/transform-object-study
```

Start a new Codex task or reload the app after installation so the Skill can be discovered.

## Usage

Attach a photograph and invoke the Skill by name:

```text
Use $transform-object-study to turn the object in this photograph into a
flattened, non-perspectival paper study with prominent contours and visible
colored-pencil marks.
```

Architecture example:

```text
Use $transform-object-study to reinterpret this building with a descriptive
bird's-eye bias, no axonometric projection, no precise perspective, a dark
painted-paper ground, and simplified window rhythms.
```

Chinese examples:

```text
使用 $transform-object-study，把照片中的建筑转化为一幅鸟瞰倾向、
非轴测、无精准透视、深色纸本质感的结构画。
```

```text
使用 $transform-object-study，把照片中的物件转化为一幅轮廓突出、
局部视角互不统一、带有明显彩铅短线笔触的纸面观察画。
```

## Workflow

### 1. Identity and topology

The Skill first inventories the subject's large masses, important openings, attachments, and structural boundary count. Simplification may remove internal detail, but it must not add, remove, split, merge, or detach principal parts.

### 2. Structure gate

A black-line diagnostic image is generated before color or texture. It must present one intact object directly on the sheet and must not be reconstructable as coherent perspective, CAD, isometric, or axonometric geometry.

If the structure becomes a cleaned tracing, a higher-camera rendering, an unfolded packaging net, or a centered technical elevation, it is rejected before styling.

### 3. Frozen material pass

After the structure is accepted, its geometry is frozen. One complete color-and-paper system is selected, and visible handmade marks are applied without restoring optical depth through shading or lighting.

## Good Subjects

- Buildings and industrial structures
- Chairs, tables, cabinets, and other furniture
- Vehicles and machines
- Appliances, tools, vessels, cartons, and containers
- Manufactured objects with a recognizable silhouette or characteristic opening

## Not Intended For

- Photorealistic image editing
- Accurate architectural visualization
- Measured perspective drawings or CAD reconstruction
- Isometric or exploded technical diagrams
- Unfolded packaging nets
- Scenes requiring realistic lighting, reflections, or spatial depth
- Exact imitation or authentication of any artist's work

## Repository Structure

```text
transform-object-study/
├── SKILL.md
├── README.md
├── LICENSE
├── agents/
│   └── openai.yaml
└── references/
    ├── architecture-view.md
    ├── color-paper-systems.md
    ├── format-composition.md
    ├── object-reverse-perspective.md
    └── visual-language.md
```

## Design Principle

The image is a sheet, not a window. Draw one intact subject on that sheet. Different parts may describe themselves from locally useful angles, but they must remain connected and must not reveal a repeatable projection system.

## License

Released under the [MIT License](LICENSE).

