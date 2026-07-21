# CloudPedagogy Cytoscape Network Renderer

Generate interactive Cytoscape.js network visualisations from structured Word documents.

The renderer reads `NETWORK`, `NODES` and `EDGES` tables from a `.docx` file and produces an interactive HTML network with labelled nodes and connections.

![Example Cytoscape network](screenshot.png)

## Features

- Word-first network authoring
- Automatic Cytoscape.js layout
- Directed and undirected connections
- Custom node labels, colours and shapes
- Relationship labels and weights
- Validation of edge sources and targets
- Standalone HTML output

## Requirements

- Python 3.9 or later
- `python-docx`

Install the dependency:

```bash
python3 -m pip install python-docx
```

## Repository files

```text
cloudpedagogy-cytoscape-network-renderer/
├── render_cytoscape_network.py
├── default_network_example.docx
├── screenshot.png
└── README.md
```

- [Download the example Word document](default_network_example.docx)
- [View the example screenshot](screenshot.png)

## Quick start

Clone the repository and enter its directory:

```bash
git clone https://github.com/cloudpedagogy/cloudpedagogy-cytoscape-network-renderer.git
cd cloudpedagogy-cytoscape-network-renderer
```

Render the included example:

```bash
python3 render_cytoscape_network.py \
  default_network_example.docx \
  --overwrite
```

The output folder is based on the document's `network_id`:

```text
output/cytoscape_networks/<network_id>/index.html
```

Open `index.html` in a web browser to explore the network.

## Create a network

Duplicate [default_network_example.docx](default_network_example.docx), rename it, and edit its three tables. Keep the `NETWORK`, `NODES` and `EDGES` headings and column names unchanged.

### NETWORK

Defines the visualisation:

| Field | Example |
|---|---|
| `schema_version` | `1.0` |
| `network_id` | `online_course_development` |
| `title` | `Online Course Development Network` |
| `description` | A short description |
| `layout` | `cose` |
| `default_directed` | `true` |

Use lowercase letters and underscores for `network_id`.

### NODES

Each row creates one node:

| Column | Purpose |
|---|---|
| `id` | Unique ID without spaces |
| `label` | Text displayed on the node |
| `type` | Item type, such as `role` or `resource` |
| `group` | Broader category |
| `description` | Additional information |
| `color` | Hex colour, such as `#8ab4f8` |
| `shape` | Shape, such as `ellipse` or `rectangle` |
| `status` | Record status, such as `verified` |

### EDGES

Each row connects two nodes:

| Column | Purpose |
|---|---|
| `id` | Unique edge ID |
| `source` | ID where the connection begins |
| `target` | ID where the connection ends |
| `relationship` | Machine-readable relationship |
| `label` | Text displayed on the connection |
| `directed` | `true` for an arrow or `false` for a line |
| `weight` | Relative strength; use `1` if unsure |
| `status` | Record status, such as `verified` |

For example, this edge:

| id | source | target | relationship | label | directed | weight | status |
|---|---|---|---|---|---|---|---|
| `edge_001` | `academic_author` | `course_content` | creates | creates | true | 1 | verified |

produces:

```text
Academic Author → creates → Course Content
```

Every `source` and `target` must exactly match an `id` in the NODES table.

## Render another document

```bash
python3 render_cytoscape_network.py my_network.docx --overwrite
```

## Troubleshooting

**Edges are missing:** check that each `source` and `target` exactly matches a node `id`. IDs are case-sensitive and should not contain spaces.

**Nodes appear without connections:** confirm that the EDGES table contains valid rows.

**Output already exists:** add `--overwrite` to replace the generated output.

## Licence

Add the selected repository licence, such as MIT, in a `LICENSE` file.
