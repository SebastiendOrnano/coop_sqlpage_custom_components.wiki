
(link in a rangeBar chart) [link to the files](https://github.com/SebastiendOrnano/coop_sqlpage_custom_components/tree/main/chart1)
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