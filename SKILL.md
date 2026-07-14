---
description: Reconstruct native editable PowerPoint
  presentations from user-provided PPT renderings,
  screenshots, design mockups, or visual references
  with high fidelity. Emphasizes visual understanding,
  structured reconstruction, independent editability,
  and staged quality verification.
name: render-to-editable-powerpoint
---

# Render to Editable PowerPoint

## 1. Skill Objective

This Skill guides an AI Agent in reconstructing native editable PowerPoint files based on visual references.

Core objectives:

-   High-fidelity recreation of page designs
-   Keep text, images, and shapes independently editable
-   Avoid screenshot-based PPTs
-   Ensure quality through staged checks

The final output should be a PowerPoint file that can be further modified, not a single image.

## 2. Core Principles

### Visual Understanding First

Interpret the input image as a design structure:

    Visual Reference
    ↓
    Structural Analysis
    ↓
    Element Breakdown
    ↓
    PowerPoint Object Reconstruction
    ↓
    Editable PPT

Analyze:

-   Page aspect ratio
-   Layout structure
-   Content hierarchy
-   Color system
-   Font hierarchy
-   Image relationships

### Editability First

Prohibit:

-   Full-page images as backgrounds
-   Screenshot collages
-   Images replacing text
-   Non-modifiable pages

Prefer:

-   Native text boxes
-   Native shapes
-   SVG icons
-   Independent image objects

## 3. Applicable Scenarios

Suitable for:

-   Creating PPTs from PPT renderings/mockups
-   Recreating pages from screenshots
-   Generating presentations from design drafts
-   Producing editable report materials

## 4. Workflow

### Phase A: Page Analysis

Identify:

-   Page dimensions
-   Title area
-   Main content area
-   Summary area
-   Layout form
-   Visual focal points

Establish a page design map:

    Page aspect ratio:
    Layout structure:
    Main modules:
    Color system:
    Visual focal points:

### Phase B: Build the Skeleton

Complete first:

-   Page dimensions
-   Background
-   Major module positions
-   Spatial relationships

Do not handle details first.

### Phase C: Text Processing

Text priority:

1.  User-provided text
2.  Original file text
3.  Recognizable text from images
4.  Placeholder text

When uncertain:

    [Text to be confirmed]

Do not fabricate data.

### Phase D: Shape Reconstruction

Use native PowerPoint objects to create:

-   Cards
-   Flows
-   Arrows
-   Connector lines
-   Decorative elements

Ensure:

-   Uniform sizing
-   Consistent spacing
-   Accurate alignment

### Phase E: Image Handling

Prefer:

1.  User-provided assets
2.  Project assets
3.  Legal external assets
4.  Self-drawn elements

Do not default to cropping images from renderings as final assets.

### Phase F: Visual Verification

Check:

-   Page structure
-   Element positioning
-   Font hierarchy
-   Image aspect ratios
-   Color consistency
-   Object editability

## 5. Multi-Page Rules

1–3 pages:

Check after each page is completed.

4–10 pages:

Check each page, and perform an overall check every 3 pages.

10+ pages:

Build a template page first, then expand in batches.

## 6. Quality Standards

The final PPT should meet:

-   Opens correctly
-   Correct page aspect ratio
-   Text is editable
-   Shapes are editable
-   Images are replaceable
-   No full-page screenshots
-   Consistent page styling

Goal:

At least 90% of major visual elements are independent editable objects.

## 7. File Management

Recommended:

    ppt_build/
    ├── source/
    ├── assets/
    ├── previews/
    ├── backups/
    └── output/

Versioning:

    presentation_v001.pptx
    presentation_v002.pptx
    presentation_final.pptx

## 8. Communication Rules

Starting a task:

State:

"First analyze the reference image structure, then rebuild step by step: layout, text, shapes, and images."

Report only key milestone phases:

-   Page analysis complete
-   Page skeleton complete
-   Visual elements complete
-   Final check complete

Do not report every single operation.

## 9. Recommended Invocation

    Please use the render-to-editable-powerpoint Skill.

    I will provide PPT renderings.

    Please reconstruct them as native editable PowerPoint files.

    Requirements:
    1. No full-page screenshots.
    2. Text, shapes, and images must be independently editable.
    3. Follow the process: analyze, skeleton, details, check.
    4. Output the final PPT file.
