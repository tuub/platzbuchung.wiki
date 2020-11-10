~OUTDATED~

There is an administration panel available for configured users. For now, you have to alter the
database user record and set the `is_admin` column value to `true`. The admin area is then available via `<APP_DOMAIN>/#/admin/locations`. 

In a future release, it will be included in the navigation for configured users.

The booking system relies on 
1. Location(s)
2. Resources within each location
3. Time slots within each resource for each day

This allows for granular access control. You start with the locations and then progress to resources and time slots.

You can date-constraint time slots to support successive extension of opening times.

You can also specify closings: Single dates or date ranges are possible.
