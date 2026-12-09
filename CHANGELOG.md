# CHANGELOG FOR CRISPY-BOOTSTRAP4

## Next Release (TBC)
* Confirmed support for Django 6.1.
* Confirmed support for Python 3.15.
* Fixed `TemplateDoesNotExist` for `bootstrap4/multifield.html` when rendering a `MultiField` layout object, by adding the missing template. The `MultiField` container now renders as a `form-row`.

## 2026.2 (2026-02-11)
* Removed support for Django 4.2, 5.0 and 5.1. 
* Confirmed support for Python 3.14.
* Confirmed support for Django 6.0.

## 2025.6 (2025-06-08)

* Added support for Python 3.13.
* Added support for Django 5.2.
* Changed `id` for help text to align with aria-describedby attribute added by Django 5.0+.

## 2024.10 (2024-10-05)

* Fixed ignoring of `css_class` attribute in `accordion.html`, `accordion-group.html` and `tab.html` templates.
* Bumped the minimum supported version of django-crispy-forms to 2.3.
* Confirmed support for Django 5.1.

## 2024.1 (2024-02-27)

* Enabled custom-control checkbox inputs when `show_form_labels` is False.

## 2023.1 (2023-10-16)

* Confirmed support for Django 4.2.
* Dropped support for Django 3.2, 4.0 and 4.1.
* Added support for Django 5.0.
* Added support for Python 3.12.
* Dropped support for django-crispy-forms 1.x.

## 2022.1

* Initial release to move the template pack from core crispy-forms to a 
  standalone template pack. 
