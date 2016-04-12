# 12th April 2016 Planning Meeting

## Goals

### 1. Make upgrades easier.
Divorce configuration from the code more cleanly.  Allow the demo and the code to be installed with less dependence.

### 2. Centralize more configuration to the Mapbook.
In GeoMoose versions before 3.0, there were many files in many locations that defined templates for how to display data.  The creates a large set of files across many directories in seemingly different languages.  This could be simplified by moving template functionality to XML/Javascript and inlining the templates with map-source and service definitions.

### 3. Be the best 100% standards based UI.
Move away from the custom PHP scripts using Mapscript to parse and return custom HTML/XML.  Instead use WMS and WFS to their fuller potential.