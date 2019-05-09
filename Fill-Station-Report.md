The following was the fill station report.  Removed since we moved towards multi-level BOMs.

```
SELECT
`tabMaterial Request Item`.parent AS "Material Request:Link/Material Request:100", 
`tabMaterial Request Item`.item_code AS "Item",
`tabMaterial Request Item`.description AS "Description::200",
`tabMaterial Request Item`.qty AS "Qty Requested::100",
`tabWork Order`.name AS "Production Order::100",
`tabWork Order`.qty AS "Production Order Qty"
FROM
`tabMaterial Request Item`
JOIN `tabMaterial Request` ON `tabMaterial Request Item`.parent = `tabMaterial Request`.name
LEFT JOIN `tabWork Order` ON `tabWork Order`.material_request = `tabMaterial Request Item`.parent
JOIN `tabItem` ON `tabMaterial Request Item`.item_code = `tabItem`.name
WHERE
`tabMaterial Request`.material_request_type = "Manufacture"
AND `tabItem`.fca = 1
AND `tabMaterial Request`.docstatus !=2
AND (`tabWork Order`.docstatus != 2 OR `tabWork Order`.name IS NULL)
AND (`tabWork Order`.production_item = `tabMaterial Request Item`.item_code OR `tabWork Order`.name IS NULL)
AND (`tabWork Order`.qty > `tabWork Order`.produced_qty OR `tabWork Order`.name IS NULL);
```