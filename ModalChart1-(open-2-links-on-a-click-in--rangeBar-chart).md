[ModalChart1 (open 2 links on a click in  rangeBar chart)](https://github.com/SebastiendOrnano/coop_sqlpage_custom_components/tree/main/ChartModal1)

This custum component conbines chart2 and ModalChart : 
* a click on a rangeBar opens a file in a popup window (from the link1) ; typically, it is useful on a timeline chart, when you want to modify quickly the starting or the duration of a sequence.
* a click on the labels on the y axis opens a file (from the link1)

a short script has to be added at the end of the child file which open in the popup window.

in the parent file : 

SELECT
    'modal_chart' as component,
    'sqlpage_dynamic_modal' as id,
    'Actualisation des dates du lot de travaux' as title,
    'Close' as close,
    TRUE as large;

```
SELECT 
    'chart_modal1'            AS component,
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
   '/e_project_workpackage/workpackage_date_edit_4.sql?workpackage_id='||w.workpackage_id as link1,
   '/e_project_workpackage/workpackage_main_edit_4.sql?workpackage_id='||w.workpackage_id as link2,
    w.workpackage_date_start_scheduled        AS value,
    w.workpackage_date_end_scheduled          AS value
  FROM project_workpackage AS w
  left join (SELECT project_id FROM project) AS p
  on w.project_id=p.project_id
  WHERE p.project_id=$project_id::INTEGER
  ORDER BY w.workpackage_date_start_scheduled ASC;

SELECT 
    w.workpackage_name                       AS series,
    w.workpackage_name  ||'    Réel'         AS label,
   '/e_project_workpackage/workpackage_date_edit_4.sql?workpackage_id='||w.workpackage_id as link1,
   '/e_project_workpackage/workpackage_main_edit_4.sql?workpackage_id='||w.workpackage_id as link2,
    w.workpackage_date_start_actual      AS value,
    w.workpackage_date_end_actual         AS value
FROM project_workpackage AS w
left join (SELECT project_id FROM project) AS p
on w.project_id=p.project_id
WHERE p.project_id=$project_id::INTEGER AND w.workpackage_date_start_actual IS NOT NULL AND w.workpackage_date_end_actual IS NOT NULL;


```
<img width="879" height="535" alt="Capture d’écran du 2026-01-10 19-35-19" src="https://github.com/user-attachments/assets/73a2cd6e-d938-4213-b35a-5cf4cf7f0be2" />
