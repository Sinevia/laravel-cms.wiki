# What are widgets?

The widgets are predefined dynamic modules which can be embedded into pages and templates (i.e. Google Maps, Contact Forms, etc). Depending on the action they perform, these may or may not have optional or requred parameters. Each widget files reside in its own directory.

# Widgets Location

/resources/widgets/{your-widget-folder}

# Widgets Files

The widgets consist of 2 files:

/resources/widgets/{your-widget-folder}
 - parameters.phtml
 - templates.phtml                                     


# Parameters

parameters:phtml - this is what displays in the CMS admin


# Template

template.phtml - this is what displays in the frontend

# Usage

Once you create a widget it will display a code, that you can copy and paste on any page you want it to display

# Frequently Asked Questions

How are widgets different than blocks? Widgets allow you to have different parameters, that you define through a form. This is why it is suitable for reusable elements, that will be created multiple times of this website, or shared on multiple CMS instances. Widget files (parameters amd template) are saved as part of the source code, and only instance definition is save in the database, while blocks are 100% saved in the DB. Widgets can be emvedded inside a block, while a block cannot be embedded inside a widget