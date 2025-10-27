# Artifacts Builder

**artifacts-builder** is a suite of tools for creating sophisticated, multi-component Claude.ai HTML artifacts using React, Tailwind CSS, and shadcn/ui components.

## Core Workflow

The process follows five steps:

1. Initialize a frontend repository via `scripts/init-artifact.sh`
2. Develop the artifact by modifying generated code
3. Bundle everything into a single HTML file using `scripts/bundle-artifact.sh`
4. Present the artifact to the user
5. Optionally test the artifact

## Technology Stack

The framework uses "React 18 + TypeScript + Vite + Parcel (bundling) + Tailwind CSS + shadcn/ui".

## Key Setup Features

The initialization script automatically configures:
- React and TypeScript through Vite
- Tailwind CSS 3.4.1 with shadcn/ui theming
- Path aliases (`@/`)
- 40+ pre-installed shadcn/ui components
- Parcel bundling configuration
- Node 18+ compatibility

## Bundling Process

The bundling script produces `bundle.html`—a self-contained artifact with all JavaScript, CSS, and dependencies embedded. The script installs necessary dependencies, creates configuration files, builds with Parcel, and inlines all assets.

## Design Recommendations

The documentation emphasizes avoiding common aesthetic pitfalls: "excessive centered layouts, purple gradients, uniform rounded corners, and Inter font."

## Testing Approach

Testing is optional and recommended only after presenting the artifact, not beforehand, to minimize latency.
