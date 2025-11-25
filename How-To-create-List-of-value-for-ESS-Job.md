To create List of value for ESS Job :

1. Goto Setup and Maintenance

2. Open Task List on right, and click Search

3. Search for **Manage Enterprise Scheduler Job Definitions**

4. Select any of search results, for example  : **Manage Enterprise Scheduler Job Definitions and Job Sets for Financial, Supply Chain Management, and Related Applications**

5. Select second Tab **Manage List of Values Source**

6. Click Add icon, to create a new list of values

7. Query sample : 
`SELECT  rownum as lov_id,
        description,
        organization_code
FROM (
 SELECT DISTINCT fvvt2.description,
    iop.organization_code 
FROM inv_org_parameters iop
JOIN fusion.fnd_vs_values_b fvvb2
    ON fvvb2.value = iop.attribute1
JOIN fusion.fnd_vs_values_tl fvvt2
    ON fvvt2.value_id = fvvb2.value_id
JOIN fusion.fnd_vs_value_sets fvvs2
    ON fvvs2.value_set_id = fvvb2.value_set_id
WHERE fvvs2.value_set_code = 'GGELOV'
  AND fvvb2.enabled_flag = 'Y'
  AND fvvt2.language = 'US'
  AND iop.attribute_category = 'GGE Division'
  ORDER BY 1
  )`