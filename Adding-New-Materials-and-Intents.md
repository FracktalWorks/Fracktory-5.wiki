## Adding New Materials and Intents

When adding a new material to Fracktory, follow these steps to ensure both the material and its intent profiles are set up correctly:

1. **Add the Material File:**
   - Place your new material XML file in `resources/materials/Fracktal Works/`.
   - Fill in all required metadata, properties, and settings (e.g., print temperature, bed temperature, cooling, etc.).
   - Set a reasonable default for `speed_print` in the material file (e.g., 60).

2. **Create Intents for the Material:**
   - In `resources/intent/base_fracktal_printer/<MaterialName>/Model <NozzleSize>/`, create intent files for each profile (engineering, visual, quick, etc.) and nozzle size (e.g., 0.4, 0.6).
   - Use existing materials (like ABS, Nylon, PC) as templates for structure and naming.
   - For engineering intents, set only `material_print_temperature`, `infill_sparse_density`, and `wall_thickness` as per the established pattern.
   - For visual and quick intents, set `speed_print` to the correct max for the material and nozzle (e.g., 100 for 0.4mm, 80 for 0.6mm for engineering materials), and adjust `material_print_temperature` as needed.

3. **Set Speed and Temperature:**
   - Ensure `speed_print` in intents matches the material's recommended max for each nozzle size and profile type.
   - For engineering profiles, do not set `speed_print` (only temperature and strength settings). (so it takes it from Material Settings itself (TBD))
   - For visual/quick, use the correct speed and temperature logic as established in the project.

4. **Consistency:**
   - Always follow the structure and logic of existing intents for similar materials.
   - Double-check that all new intents and material files are consistent with project standards for speed, temperature, and other key settings.

5. **TBD: **
   - Set up flow limited as per nozzles sizes speeds in Quality Settings instead.

This process ensures new materials are fully integrated and behave as expected in Fracktory.