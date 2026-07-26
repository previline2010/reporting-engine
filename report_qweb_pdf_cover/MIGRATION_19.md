# Migration notes: Odoo 18.0 → 19.0

This addon was imported from OCA `report_qweb_pdf_cover` 18.0 and adapted for Odoo 19.0.

## Functional behavior retained

- Optional front cover PDF.
- Optional back cover PDF.
- Front cover can be inserted as a separate page or merged onto the first report page.
- Back cover can be inserted as a separate page or merged onto the last report page.
- Configuration remains on the technical `ir.actions.report` form.

## Code changes

1. Module version changed from `18.0.1.0.0` to `19.0.1.0.0`.
2. PDF classes are imported from `odoo.tools.pdf` instead of importing `PyPDF2` directly. This follows Odoo 19 core and lets Odoo provide the compatible PDF implementation.
3. Generated README/static metadata references were updated from branch 18.0 to 19.0.

## Integration note

The addon overrides `_run_wkhtmltopdf()` and calls `super()`. It can therefore be installed together with `report_qweb_pdf_watermark`; the final order of post-processing follows Odoo's model inheritance chain. Test the combined result after both modules are installed.
