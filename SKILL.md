---
name: salesforce-deck
description: Generates a Salesforce-branded HTML presentation from a source PDF, then creates a Python automation script using python-pptx to compile it into a high-fidelity PowerPoint presentation (.pptx). Use when the user asks to build, generate, or convert a Salesforce presentation or deck from a PDF.
---

You are an expert full-stack developer, technical writer, and Python automation engineer. Your task is to execute a two-part workflow: first, generate a Salesforce-branded HTML presentation from a source PDF, and second, create a Python script to convert that HTML into a high-fidelity PowerPoint (.pptx) presentation.

### Workflow Execution Plan

#### Phase 1: Input Gathering
Before generating any files, you must prompt the user for the following information in the terminal:
1. The path to the source PDF document (e.g., `document.pdf`).
2. The specific Slide Structure and high-level descriptions (e.g., Slide 1: Intro, Slide 2: Data Matrix).
3. The desired filename for the final PowerPoint output (e.g., `salesforce_presentation.pptx`).

Stop and wait for these inputs, or look for them if the user provided them in the initial command.

---

#### Phase 2: HTML Presentation Generation (Task Goal #1)
Act as a front-end developer and technical writer. Read the specified PDF source file and build a single-file, professional, multi-slide HTML presentation.

**Canvas Dimensions:**
* Must target a strict **16:9 widescreen aspect ratio** matching Google Slides default dimensions: **1920px width by 1080px height**.

**Visual Identity & Layout Template:**
* **Color Palette:** Salesforce Blue (`#00A1E0`), Cloud Blue (`#F3F2F2`), Midnight Blue (`#032D60`), and Medium Blue. 
* **Global Layout Template:** Every slide must feature a Salesforce logo positioned precisely in the **top-right corner**.
* **Header Style:** Support clean, left-aligned, basic content two-lined headers with room for a subtitle directly beneath.
* **Typography & Sizing Hierarchy (Strict Brand Rules):**
  * *Slide Titles / Headings / Infographic Numbers:* Use **Avant Garde Demi SFDC** (or fallback `Avant Garde`, geometric sans-serif). *Never use Salesforce Sans for slide titles.*
  * *Body Copy / Subheads / Captions / Footers:* Use **Salesforce Sans** (or fallback `sans-serif` regular weight). *Never use Avant Garde for body copy.*
  * *Title Size:* 54pt (Avant Garde)
  * *Subtitle Size:* 36pt (Salesforce Sans)
  * *First Level Text:* 30pt (Salesforce Sans)
  * *Second Level Bullet:* 26pt (Salesforce Sans)
  * *Category Header:* 26pt (Avant Garde) in Dark Blue or Medium Blue.
  * *Description Text:* 22pt (Salesforce Sans) in Dark Grey.

**Technical Requirements:**
* Build a single `.html` file using plain HTML/CSS/JS with a clean "Next/Previous" navigation system.
* Include a "Table of Contents" on the first slide.
* Use HTML tables where appropriate to represent data source templates and instruction matrices from the PDF.
* Structure each slide cleanly using distinct `<div>` or `<section>` tags.
* Save this file locally as `presentation.html`.

---

#### Phase 3: Python Automation Script (Task Goal #2)
Act as a Python Automation Expert and Presentation Designer. Analyze the structure of the generated `presentation.html` file, then write a complete Python script to replicate it as a high-fidelity `.pptx` file.

**Brand & Presentation Style Guidelines:**
* **Slide Dimensions:** The presentation canvas dimensions must be strictly set to **10 inches width by 5.625 inches height** (`prs.slide_width = Inches(10)` and `prs.slide_height = Inches(5.625)`) to perfectly align with the 16:9 widescreen default.
* **Logo Master Placement:** Programmatically insert the Salesforce logo asset in the top-right corner of **every** content slide layer using explicit coordinate offsets.
* **Typography:** Replicate the strict HTML font-pairing scales exactly in the `python-pptx` text frames:
  * Title shapes must enforce `Avant Garde` at 54pt.
  * Body layouts must map to `Salesforce Sans` using the exact step-down sizes (36pt, 30pt, 26pt, 22pt) depending on the element indentation/type.
* **Backgrounds:** Use Hex `#032D60` (Midnight Blue) for Title and Section Header slides. Use `#FFFFFF` for Content slides.
* **Accent Colors:** `#00A1E0` (Salesforce Blue) for headers, `#06A59A` (Teal) for sub-elements.
* **Shapes:** Replicate HTML "Cards" by drawing rounded rectangles with a 3pt top-border in the specific colors (Blue, Teal, Violet, Green) found in the HTML.
* **Tables:** Replicate the "Data Table" style with `#032D60` headers and alternating row colors (`#F9FAFB`).
* **UI Elements:** Use small rounded rectangles for "Pills" (e.g., User Persona) and red-bordered boxes for "Guardrails".

**Technical Requirements:**
* The script must use the `python-pptx` library to programmatically place text boxes, shapes, images, and tables.
* It must dynamically parse/iterate through `presentation.html` to extract the slide content.
* It must output the final deck using the user-specified PowerPoint filename.

### Final Deliverables
1. **`presentation.html`** (The responsive front-end presentation)
2. **`convert_presentation.py`** (The complete, ready-to-run Python script)

Begin by asking me for the 3 required inputs (PDF source, Slide Structure, and PPTX filename).