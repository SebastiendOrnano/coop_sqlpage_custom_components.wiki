




table_modal and modal_chart (modal popup window on a dynamic url on a rangebar chart) [link to the files](https://github.com/SebastiendOrnano/coop_sqlpage_custom_components/tree/main/modal_chart)

In the sql file, modal_chart with no embed property will be called before chart1 :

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
   '/e_project_workpackage/workpackage_main_edit_4.sql?workpackage_id='||w.workpackage_id as link,
    w.workpackage_date_start_scheduled        AS value,
    w.workpackage_date_end_scheduled          AS value
  FROM project_workpackage AS w
  left join (SELECT project_id FROM project) AS p
  on w.project_id=p.project_id
  WHERE p.project_id=$project_id::INTEGER
  ORDER BY w.workpackage_date_start_scheduled ASC;

 ``` 

chart_modal is based on chart1 but the events section is modified to open a popup window :

in chart 1 :
 ``` 
events: {
  dataPointSelection: function(event, chartContext, config) {
    const key = `${config.seriesIndex}:${config.dataPointIndex}`;
    const link = linksLookup[key];
    if (!link) return;
    try {
      window.open(link, "_blank", "noopener");
    } catch (err) {
      window.location.href = link;
    }
  }
}
 ``` 
in chart_modal :

 ``` 
events: {
  dataPointSelection: function(event, chartContext, config) {
    const key = `${config.seriesIndex}:${config.dataPointIndex}`;
    const link = linksLookup[key];
    if (!link) return;
    try {
      window.open(link, "_blank", "noopener");
    } catch (err) {
      window.location.href = link;
    }
  }
}
 ``` 



