[link to the templates : table_modal and modal_chart](https://github.com/SebastiendOrnano/coop_sqlpage_custom_components/tree/main/ChartModal)

ModalChart is a combination of 2 SQLpage custom components and a small script: 

* chart_modal : it is possible to add a link on a rangebar chart so it will possible to open a file on a click on a bar
* modal_chart : the file is open in a popup child window
* ScriptChildModalFile.sql : this script shoudl be added in the called file (in the below example, the script should be added to workpackage_date_edit_4.sql) ; this script is necessary to refresh the parent file when closing the modal).

Typically,ModalChart is usefull on a timeline chart, when you want to modify quickly the starting or the duration of a sequence.

The parent file call the 2 custom components and a link property is added in the low level parmeters 

 ``` 
SELECT
    'modal_chart' as component,
    'sqlpage_dynamic_modal' as id,
    'Doc attached' as title,
    'Close' as close,
    TRUE as large;

SELECT 
    'chart_modal'            AS component,
    'Workpackage Timeline' AS title,
    'rangeBar'         AS type,
    TRUE               AS time,
    TRUE               as horizontal,
    'green'            AS color,
    'blue'             AS color,
    $date_start_mini   AS xmin,
    $date_end_max      AS xmax;

SELECT 
    w.workpackage_name                       AS series,
    w.workpackage_id                         AS _sqlpage_id,
    w.workpackage_name  ||'    Planififié'    AS label,
   '/e_project_workpackage/workpackage_date_edit_4.sql?workpackage_id='||w.workpackage_id as link,
    w.workpackage_date_start_scheduled        AS value,
    w.workpackage_date_end_scheduled          AS value
  FROM project_workpackage AS w
  left join (SELECT project_id FROM project) AS p
  on w.project_id=p.project_id
  WHERE p.project_id=$project_id::INTEGER
  ORDER BY w.workpackage_date_start_scheduled ASC;

 ``` 

chart_modal is based on chart1 but the events section is modified to open a popup window and functions have been added to send a refresh message to the parent file when closing (but this works only if a small script is added to the child file)



<img width="1148" height="548" alt="Capture d’écran du 2026-01-10 19-37-36" src="https://github.com/user-attachments/assets/58df3b1f-65a0-445d-9fde-30c42f7f0583" />

