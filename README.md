# Render to Editable PowerPoint Skill

> An AI Agent Skill for reconstructing high-fidelity, native editable
> PowerPoint presentations from rendered images, screenshots, and visual
> references.

![PowerPoint](https://img.shields.io/badge/PowerPoint-Editable-blue)
![AI Agent](https://img.shields.io/badge/AI-Agent-orange)
![Presentation](https://img.shields.io/badge/Task-PPT%20Reconstruction-green)

------------------------------------------------------------------------

## Overview

`render-to-editable-powerpoint` is an AI Agent Skill designed to
transform visual references into fully editable PowerPoint
presentations.

Given a rendered slide image, screenshot, PDF page, or design mockup,
the Skill guides an AI agent to understand the visual structure and
rebuild it as a native PowerPoint document.

Unlike traditional image-to-PPT conversion approaches, this Skill does
not simply place screenshots into slides. Instead, it focuses on:

-   Visual understanding
-   Layout reconstruction
-   Native PowerPoint object creation
-   Independent element editing
-   Visual quality verification

The final result is a PowerPoint file that can continue to be modified,
reused, and expanded.

------------------------------------------------------------------------

# Features

## 1. High-Fidelity Slide Reconstruction

The Skill analyzes the reference image and reconstructs:

-   Slide proportions
-   Layout structure
-   Information hierarchy
-   Typography levels
-   Color systems
-   Image placement
-   Graphic relationships
-   Visual emphasis

The goal is not only to reproduce appearance, but also to recover the
original design logic.

------------------------------------------------------------------------

## 2. Native Editable PowerPoint Output

The generated presentation keeps elements independent:

  Element         Editable
  --------------- ----------
  Text            ✅
  Shapes          ✅
  Lines           ✅
  Icons           ✅
  Images          ✅
  Charts          ✅
  Layout blocks   ✅

The Skill avoids:

-   Full-slide screenshots
-   Rasterized pages
-   Image-based text
-   Non-editable backgrounds

------------------------------------------------------------------------

## 3. Agent-Oriented Workflow

The Skill is designed for AI agents with PowerPoint creation
capabilities.

Possible execution methods include:

-   Browser-based AI agents
-   Desktop computer-use agents
-   PowerPoint automation workflows
-   Script-based generation tools
-   Other presentation-generation frameworks

The Skill does not depend on a specific automation framework.

------------------------------------------------------------------------

## 4. Human-in-the-Loop Design Process

The workflow emphasizes transparency.

Typical stages:

    Reference Analysis
            ↓
    Layout Reconstruction
            ↓
    Text & Graphic Creation
            ↓
    Image Processing
            ↓
    Visual Verification
            ↓
    Editable PPT Output

Users can review intermediate results and request modifications.

------------------------------------------------------------------------

# Design Philosophy

## Structure Before Details

The reconstruction process follows:

    Information Structure
            ↓
    Page Composition
            ↓
    Alignment & Spacing
            ↓
    Typography
            ↓
    Color System
            ↓
    Images
            ↓
    Decorative Details

A correct structure is considered more important than copying minor
decorative elements.

------------------------------------------------------------------------

## Editable Over Screenshot Similarity

The Skill prioritizes:

    Native Editable PPT
            >
    Screenshot-Like Appearance

A slide that looks identical but cannot be edited is considered an
unsuccessful result.

------------------------------------------------------------------------

# Workflow

## Step 1: Analyze Reference

The agent first identifies:

-   Page ratio
-   Content areas
-   Layout pattern
-   Visual hierarchy
-   Color palette
-   Image style
-   Graphic elements

Example analysis:

    Page:
    16:9

    Structure:
    Top title area
    +
    Three-column information blocks
    +
    Bottom summary statement

    Style:
    Scientific presentation
    Blue and white theme

------------------------------------------------------------------------

## Step 2: Build Slide Skeleton

Create:

-   Slide size
-   Background
-   Main sections
-   Large-scale layout blocks

At this stage, focus on composition rather than details.

------------------------------------------------------------------------

## Step 3: Add Text and Typography

Text priority:

1.  User-provided text
2.  Original document text
3.  Clearly readable reference text
4.  Placeholder text

When content cannot be confirmed:

    [Text to be confirmed]

The Skill should not invent technical information.

------------------------------------------------------------------------

## Step 4: Reconstruct Visual Elements

Create editable objects:

-   Cards
-   Flow diagrams
-   Arrows
-   Connectors
-   Icons
-   Decorative elements

Maintain:

-   Consistent size
-   Consistent spacing
-   Accurate alignment
-   Clear hierarchy

------------------------------------------------------------------------

## Step 5: Process Images

Preferred sources:

1.  User-provided assets
2.  Project assets
3.  Approved external resources
4.  Self-created graphics

Avoid directly cropping images from screenshots unless explicitly
allowed.

------------------------------------------------------------------------

## Step 6: Visual Verification

Check:

### Structure

-   Is the layout consistent?
-   Are proportions correct?

### Visual Style

-   Are fonts and colors close?
-   Are images correctly placed?

### Editability

-   Can text be selected?
-   Can shapes be modified?
-   Can images be replaced?

------------------------------------------------------------------------

# Example Usage

## User Prompt

    Please use render-to-editable-powerpoint Skill.

    I will provide PPT rendering images.

    Rebuild them into a native editable PowerPoint.

    Requirements:

    1. Do not insert the entire image as a slide background.
    2. Keep text, shapes and images independently editable.
    3. Follow the workflow:
       analysis → skeleton → details → verification.
    4. Output the final PPTX file.

------------------------------------------------------------------------

# Recommended Repository Structure

    render-to-editable-powerpoint/

    ├── README.md
    ├── SKILL.md
    │
    ├── examples/
    │   ├── reference.png
    │   ├── result.pptx
    │   └── comparison.png
    │
    ├── docs/
    │   └── workflow.md
    │
    └── LICENSE

------------------------------------------------------------------------

# Limitations

The Skill does not guarantee:

-   Exact original fonts when unavailable
-   Recovery of missing source assets
-   Pixel-perfect reproduction of every decorative detail

When information is incomplete, priority is:

1.  Design structure
2.  Visual hierarchy
3.  Editability
4.  Fine details

------------------------------------------------------------------------

# Roadmap

Future improvements:

-   Automatic slide structure recognition
-   AI-based vector reconstruction
-   Better SVG generation
-   More presentation style templates
-   Improved multi-page consistency checking

------------------------------------------------------------------------

# License

MIT License

------------------------------------------------------------------------

# Author

Created for AI-assisted PowerPoint reconstruction workflows.
