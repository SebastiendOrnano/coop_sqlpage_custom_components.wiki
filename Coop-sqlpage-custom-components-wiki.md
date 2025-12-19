
# Intro

## SQLPage component templates

SQLPage templates are handlebars[^1] files that are used to render the results of SQL queries.

[^1]: https://handlebarsjs.com/

### Default components

SQLPage comes with a set of default components that you can use without having to write any code.
These are documented on https://sql.datapage.app/components.sql

### Custom components

You can [write your own component templates](https://sql.datapage.app/custom_components.sql)
and place them in the `sqlpage/templates` directory.
To override a default component, create a file with the same name AS the default component.
If you want to start FROM an existing component, you can copy it FROM the `sqlpage/templates` directory
in the SQLPage source code.

# coop_sqlpage_custom_components

## Context

## chart1 (link in a rangebar chart)

## chart2 (link in a rangebar chart)

## table2 and modal2 (modal popup window on a dynamic url)