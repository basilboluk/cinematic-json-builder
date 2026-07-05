# Cinematic JSON Prompt Builder

A web-based tool to view, edit, format, repair, query, transform, and validate cinematic JSON prompts for diffusion-based AI image and video models.

## About

This project provides a web-hosted editor for quickly building highly detailed JSON prompts to drive AI diffusion models for image and video generation.
It is based on Jos de Jong’s JSON editor stack (`svelte-jsoneditor` / `vanilla-jsoneditor`) and uses JSON Schema (draft 2020‑12) for validation.

The prompt structure follows professional cinematic workflow and terminology. It encodes know-how from:

- Director
    
- Screenwriter
    
- Executive producer
    
- Director of photography
    
- Camera assistant
    
- Production designer
    
- Storyboard artist
    
- Set decorator
    
- Gaffer / lighting designer
    
- Costume designer
    
- VFX / CG artist
    
- Compositing artist
    
- Prompt engineer
    
- Editor
    

The editor lets you:

- Load a JSON Schema to validate the prompt data you create.
    
- Work with structured scene graphs that describe subjects, blocking, camera, lighting, backgrounds, and art direction in detail.
    
- Use form-based controls for enums and common properties to speed up editing and keep scenes and characters consistent.
    
- Load existing prompt JSON files, modify them inside the app, and re-validate against the schema.
    
- Export validated prompt data as JSON for use in AI image/video pipelines.
    

You can customize the tool by supplying your own JSON Schemas with your own property sets, enums, and selection logic.

A live example is available at:  https://json.furtherium.com/

If you find this project useful, please consider supporting the related initiative:

- Project: **“AI-powered Unmanned Aerial Firefighting”** – https://www.furtherium.com/p2
    
- Petition (Change.org): https://chng.it/mtv46zdz7B
    
- Donations (GoFundMe): https://gofund.me/6e9915e7
    

## Features

- Web-based JSON editor for cinematic prompts.
    
- Schema-driven validation with JSON Schema.
    
- Tree and text editing modes.
    
- Form-based editing for fast, consistent prompt creation.
    
- Load, edit, validate, export, and download prompt JSON files.
    
- Support for custom schemas and custom form mappings.
    
- Built for structured prompts covering scene intent, subjects, camera, lighting, background, art direction, and render constraints.
    

## Usage

### 1. Deploying on your hosting

1. Create a new site on a domain or subdomain of your hosting provider.
    
2. Point the domain name to the site’s root folder (typically `public_html` on shared hosting).
    
3. Upload the project files into this root folder so that `index.html` is served at `https://yourdomain.com/`.
    
4. Enable SSL (HTTPS) for your domain so you can access the editor securely at `https://yourdomain.com`.
    

After deployment, open the site in your browser. You should see the JSON editor with:

- Left upper pane: tree/text JSON editor (powered by `vanilla-jsoneditor`).
    
- Left lower pane: forms for structured prompt input.
    
- Right pane: exported JSON preview.
    

### 2. Selecting or adding a schema

The editor uses JSON Schema to validate your prompts.

- To use the built-in schema, choose **“Schema Prompt C”** in the schema selector (top-left toolbar) and click **“Load schema”**.
    
- To use your own schema:
    
    - Place your schema file(s) under `public_html/schemas/*.json`.
        
    - Ensure the schema is compatible with JSON Schema draft 2020‑12 (or similar).
        
    - Add your schema file name to the schema selector (edit `index.html` -> `<header>` section).
        
    - Click **“Load schema”** to apply it.
        

Once a schema is loaded, the editor will validate the JSON prompt structure as you edit, both via forms and directly in the tree/text editor.

### 3. Editing via forms (recommended for complex prompts)

The **lower-left form pane** is designed for fast, structured editing of complex cinematic prompts:

- Each form field maps to a property in the JSON structure (for example: `scene_intent`, `subject_blocking.human_subject`, `camera_grammar`, `lighting_grammar`, `background`, `art_direction`, `render_constraints`, etc.).
    
- Single-select fields are used for enums (e.g. camera angles, lighting setups, aspect ratios).
    
- Multi-select fields let you choose multiple roles, states, or descriptors (e.g. character roles, wardrobe elements, payload configurations).
    

Workflow:

1. Load your schema (e.g. “Schema Prompt C”).
    
2. Fill out the forms in the lower-left pane to describe:
    
    - Scene intent (production, mood, scene/shot/take)
        
    - Product line / use case
        
    - Human and non-human subjects (roles, wardrobe, payloads, textures, positions)
        
    - Blocking and actions
        
    - Camera grammar (view, movement, lens, exposure, etc.)
        
    - Lighting grammar (time of day, weather, motivated sources, highlights, shadows, effects)
        
    - Background (location, environment, details)
        
    - Art direction (color grading, style, effects)
        
    - Render constraints (model parameters, precision)
        
3. As you change form values, the JSON in the upper-left editor is automatically patched and kept in sync.
    
4. If you later edit values directly in the JSON editor, they will be reflected back into the forms when you re-sync.
    
    > Note: The forms are optimized for the primary instances defined in the schema (e.g. the first subject branch). If you duplicate branches for multiple characters or objects, the duplicated branches will not be wired to the form controls and can be edited directly in the tree/text editor.
    

### 4. Editing directly in the JSON editor

You can work without forms if you prefer raw JSON editing:

- Right-click in the upper-left JSON editor to open the context menu.
    
- Use actions such as **“Insert after”**, **“Insert before”**, **“Duplicate”**, **“Delete”**, or add **“+ Object”**, **“+ Array”**, and **“+ Value”** nodes.
    
- Switch between:
    
    - **Tree mode** – structured editing with collapsible nodes.
        
    - **Text mode** – full JSON code editing.
        

This is useful when:

- You want to add multiple characters, cameras, or payload branches that go beyond the default form wiring.
    
- You need advanced structural changes or custom properties that aren’t exposed in the forms.
    

### 5. Duplicating branches (multiple characters, cameras, etc.)

To reuse a configured set of properties (e.g. to add another character with similar structure):

1. Configure the branch once using the forms and/or tree editor (for example `subject_blocking.human_subject`).
    
2. In the tree editor, right-click on the branch and choose **“Duplicate”**.
    
3. Optionally rename the new branch (for clarity, e.g. `human_subject_2`).
    
4. Edit the properties in the duplicated branch directly in the JSON editor.
    

The original branch remains linked to the forms; the duplicated branch is independent and will not be overwritten when you change the forms.

### 6. Exporting and downloading JSON prompt files

When your prompt is ready:

1. Click **“Export JSON”** to generate the current JSON in the right pane.
    
    - You can click this periodically to check your progress and validate the structure.
        
2. Enter a desired file name in the **“File name:”** input (top toolbar).
    
3. Click **“Download JSON”** to save the file to your local machine.
    

The downloaded file is a standard JSON prompt that you can feed into your AI diffusion pipeline or store in version control.

### 7. Loading existing JSON prompt files

You can load previous prompt files in two ways:

- **Via file upload**:
    
    - Click **“Load JSON (file)”** in the toolbar.
        
    - Select a `.json` file from your local filesystem.
        
    - The contents are loaded into the editor and validated against the current schema.
        
    - The forms are updated to reflect the loaded values where mappings exist.
        
- **Via copy/paste**:
    
    - Switch the JSON editor to **text mode**.
        
    - Paste your JSON content into the editor.
        
    - Switch back to **tree mode** if desired.
        

---

## Customization and Modification

### 1. Custom JSON Schemas

You can fully adapt this tool to your own prompt design by supplying custom JSON Schemas:

- Place your schema files under:  
    `public_html/schemas/*.json`
    
- Design schemas that describe:
    
    - Your cinematic or domain-specific properties.
        
    - Allowed values (enums), ranges, and types.
        
    - Nested structures for scenes, subjects, cameras, lighting, backgrounds, etc.
        

You can author or edit these schemas using the same JSON editor:

1. Open the editor.
    
2. Work in a separate tab or instance to edit your schema files.
    
3. Save them as `.json` under `public_html/schemas/` and edit `index.html` in the `<header>` section for a path to new schema.
    
4. Reload the main editor and select your new schema via the schema dropdown, then click **“Load schema”**.
    

Once a schema is loaded, all subsequent prompt editing and validation will use your custom structure.

### 2. Modifying form behavior (index.html)

If you add new properties to the schema or change property names, you will likely want the lower-left form pane to reflect these changes. To do so, edit `index.html` in the web root (`public_html/index.html`):

1. **Form structure section**:
    
    - Locate the `<div id="form-panel">` section.
        
    - Add or modify `<div class="field-group">` blocks with appropriate labels, `<input>`, `<select>`, or `<textarea>` elements.
        
    - Ensure `id` attributes are unique and descriptive (e.g. `f-human-role`, `f-camera-angle`, etc.).
        
2. **Form-to-JSON mapping (`buildPatchFromForm`)**:
    
    - Find the JavaScript function `function buildPatchFromForm()`.
        
    - Add or update mappings so each form field (`f-...`) writes to the correct path in the JSON structure (e.g. `scene_intent.shot.shot_type`, `subject_blocking.human_subject.description.wardrobe`, `camera_grammar.camera_angle`).
        
    - Choose the appropriate handling:
        
        - Single select → scalar enum value.
            
        - Multi-select → array of strings.
            
        - Text/number input → scalar value.
            
3. **JSON-to-form mapping (`syncEditorToForm`)**:
    
    - Find `function syncEditorToForm()`.
        
    - Add or update assignments so existing JSON values populate the corresponding form controls when a prompt is loaded or when you sync from the editor.
        
4. **Event wiring**:
    
    - At the bottom of `index.html`, the `formIds` array lists all form element IDs used for synchronization.
        
    - Add any new form IDs to this array so changes in those fields trigger `syncFormToEditor()`.
        

By keeping the schema and the form wiring aligned, you ensure a smooth experience:

- The schema defines what a “valid” cinematic prompt looks like.
    
- The forms guide the user through choosing valid combinations of properties.
    
- The editor’s tree/text mode gives full control when you need to go beyond the form presets.

- - -

## Roadmap

- Add support for multiple schema presets from the UI.
    
- Improve automatic mapping between schema properties and form controls.
    
- Expand branch duplication support for repeated subjects and objects.
    
- Add import/export of schema presets.
    
- Add preset packs for different prompt styles and workflows.
    
- Add validation hints directly in the form fields.
    
- Add live examples and sample prompt files.
    

## Attribution

This repository contains a specialized cinematic prompt editor adapted from an existing JSON editor foundation, with custom schema support, prompt-specific form controls, and workflow-oriented UI changes.

## License

`jsoneditor` is released as open source under the permissive the ISC License.
This project is distributed under the same license as the upstream project, unless otherwise stated.

## Contributing

### Project Status 

This project is actively evolving. The current focus is on schema-driven prompt editing, structured form controls, and reliable JSON export/import workflows.`

### Notes

This repository is intended for users who need structured, schema-driven prompt creation. - The editor is optimized for complex cinematic prompts rather than free-form text generation. - Custom schema and form changes may require updates in `index.html`.``

