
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

## chart1 (link in a rangeBar chart)
COOP is mainly a project management template. In a project, you have to display timelines showing the starting and ending dates of the work packages. You have often to update those dates. In sophisticated project management software programs, you can change the date by moving manually the limit of the rangeBar or by opening a popup form on a click on the rangeBar. 

<img width="1165" height="499" alt="Capture d’écran du 2025-12-19 12-30-37" src="https://github.com/user-attachments/assets/71516b6d-002b-4620-ad9d-09bac9821dba" />

**chart1** is a variant of the standard chart component, where he adds the possibility to open a sql file on a click on the rangeBar. You can choose to open, in a new tab, a facts sheet or a form to modify the starting and ending dates.
 
You have to call the component "chart1" instead of "chart" :
 ``` 
`SELECT `
    `'chart1'            AS component,`
    `'Workpackage Timeline' AS title,`
    `'rangeBar'         AS type,`
    `TRUE               AS time,`
    `TRUE               as horizontal,`
    `'green'            AS color,`
    `'blue'             AS color,`
    `$date_start_mini   AS xmin,`
    `$date_end_max      AS xmax;`

 ``` 
And you have to introduce your link in the data select :
 ``` 
` SELECT `
    `w.workpackage_name                       AS series,`
    `w.workpackage_name  ||'    Planififié'    AS label,`
   `'http://localhost:8080/e_project_workpackage/workpackage_main_edit_4.sql?workpackage_id='||w.workpackage_id as link,`
    `w.workpackage_date_start_scheduled        AS value,`
    `w.workpackage_date_end_scheduled          AS value`
  `FROM project_workpackage AS w`
  `left join (SELECT project_id FROM project) AS p`
  `on w.project_id=p.project_id`
  `WHERE p.project_id=$project_id::INTEGER`
  `ORDER BY w.workpackage_date_start_scheduled ASC;`

 ``` 

## chart2 (link in a rangeBar chart)

**chart2** is a variant of chart1. It was develop for a timeline where the rangeBar were very short. So it was tricky to click on the rangeBar. With chart2, it is possible to click on the labels of the y-axis.

<img width="850" height="509" alt="Capture d’écran du 2025-12-19 13-37-09" src="https://github.com/user-attachments/assets/de34f3c1-2162-4490-8ac8-d16f46c38555" />


## table2 and modal2 (modal popup window on a dynamic url)