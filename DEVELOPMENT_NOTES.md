# PIFAGOR LAB — Development notes

These notes describe the current project as supplied. They do not change the website's code, calculations, layout, text, or behavior.

## Project structure

- `index.html` contains the page structure, the eight scenario cards, calculator panels, input controls, result area, material-cost controls, and safety note.
- `styles.css` contains the visual design, responsive layouts, component states, and presentation-mode styling.
- `app.js` contains the scenario definitions, input handling, calculations, diagram updates, material-cost calculation, copy action, and presentation-mode toggle.
- `README_Qaraqalpaq.txt` contains the original Qaraqalpaq instructions for opening and using the application.

## How the calculator works

1. The user selects one of the eight scenarios in `index.html`.
2. `showScenario()` in `app.js` loads that scenario's title, description, fields, labels, and hint.
3. Input changes call `calculate()`.
4. `calculate()` converts entered values to metres, validates the inputs, and uses `Math.hypot(a, b)` to calculate the right-triangle hypotenuse.
5. The 90-degree check compares the measured diagonal with the calculated diagonal and uses a 1% difference threshold.
6. The fit check compares the entered object length with the opening's calculated diagonal. It does not model rotating or tilting the object through the opening.
7. `draw()` updates the SVG triangle and its labels.
8. `updateMaterial()` calculates an estimated material cost from quantity, unit price, and the selected reserve percentage. A quantity in metres is populated from the calculated diagonal; other units require a manually entered quantity.

## Manual test checklist

Use these checks after opening `index.html` in a browser. They are test suggestions, not claims that the tests have already passed.

- Open each of the eight scenario cards and confirm that its title, description, fields, and hint appear.
- For a standard calculation, enter 3 and 4 metres and confirm that the diagonal is 5 metres.
- Change the unit to centimetres and feet and confirm that the displayed answer uses the selected unit.
- Enter zero or leave a required measurement empty and confirm that the validation message appears.
- In the 90-degree check, compare 3, 4, and 5 and then change the measured diagonal to check the mismatch message.
- In the fit check, compare an object length shorter than the diagonal and then longer than the diagonal.
- Change the material unit between metres and manually entered units; check that the quantity field switches between automatic and editable.
- Enter a material price and reserve percentage and verify the displayed total using: quantity × (1 + reserve percentage) × unit price.
- Test the copy-result button in a browser context that permits clipboard access.
- Test the presentation-mode button and the layout at desktop and narrow mobile widths.
- Confirm that the page still opens when the device is offline.

## Important scope and limitations

This is a geometry helper, not an engineering design or safety certification tool. The right-triangle calculation alone does not verify structural strength, load capacity, building-code compliance, ramp accessibility, safe ladder placement, or whether an object can physically be maneuvered through an opening. Material prices are entered by the user and are not retrieved from a live market source.

## Change record

The original project files were retained byte-for-byte in this review copy. This document is an additional explanation and test checklist; it does not certify who authored the original files or how they were created.
