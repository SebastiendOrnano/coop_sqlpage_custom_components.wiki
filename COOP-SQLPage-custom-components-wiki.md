
# Intro

## SQLPage component templates

SQLPage templates are [handlebars](https://handlebarsjs.com/) files that are used to render the results of SQL queries.


### Default components

SQLPage comes with a set of default components that you can use without having to write any code.
These are documented on https://sql.datapage.app/components.sql

### Custom components

You can [write your own component templates](https://sql.datapage.app/custom_components.sql)
and place them in the `sqlpage/templates` directory.
To override a default component, create a file with the same name AS the default component.
If you want to start FROM an existing component, you can copy it FROM the `sqlpage/templates` directory
in the SQLPage source code.

# COOP SQLPage custom components

## Context
The following custom components had been developed as part of the COOP template to add features that are not available in the standard SQLPage components.

Disclaimer: _I am a self-taught developer. I copy and paste snippets of code found in forums or tutorials or created using AI engines. I don't even understand always what I am pasting ! A professional developer will surely be able to produce a faster and cleaner code. Your comments and suggestions are therefore welcome!_

## chart1 (link in a rangebar chart)

## chart2 (link in a rangebar chart)

## table2 and modal2 (modal popup window on a dynamic url)