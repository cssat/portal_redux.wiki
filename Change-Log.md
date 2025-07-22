Changes made to code from sql_dev will be listed here:

- prod_update_rptPlacement_after_CA_LOAD.sql
changed:
```
update  base.rptPlacement_events
set  rptPlacement_events.cd_epsd_type = ptd.cd_epsd_type
from placement_fact pf
join PLACEMENT_TYPE_DIM ptd on pf.ID_PLACEMENT_TYPE_DIM=pf.ID_PLACEMENT_TYPE_DIM
where pf.id_placement_fact=rptPlacement_events.id_placement_fact
```
to
```
update  portal_redux.rptPlacement_events
set  rptPlacement_events.cd_epsd_type = ptd.cd_epsd_type
from portal_redux.placement_fact pf
join portal_redux.PLACEMENT_TYPE_DIM ptd on pf.ID_PLACEMENT_TYPE_DIM=ptd.ID_PLACEMENT_TYPE_DIM
where pf.id_placement_fact=rptPlacement_events.id_placement_fact;
```

- changed global variables to fix memory issue on annie
`SET temptable_max_ram=64MB;`
`SET max_heap_table_size = 300000000;`
