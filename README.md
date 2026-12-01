# Campus transit data

`flexigo-20261019.json` is a snapshot of weekday campus transit routes, taken from the FlexiGo website. It is not a live feed.
`campus-transit.csv` is a simplified view of the JSON. It shows one row for each stop on each route instance, and excludes some operational details that are blank in the JSON (vehicle, driver, live status).

## CSV fields (relevant)

- Route: `route_id`, `route_name`, `route_group`, `direction`, `service_date`, `timezone`, `route_color`, `route_path`.
- Stop: `stop_sequence`, `stop_id`, `stop_name`, `stop_type`, `latitude`, `longitude`, `planned_arrival`, `planned_departure`.
- Planned times use FlexiGo's HHMM format. Blank planned times were not provided in the source.

## Fields not included (irrelevant)

These fields are empty or null in this snapshot's JSON, so they are blank in the CSV too:

- Route vehicle and driver fields: `activeVehicle`, `driverId`, `driverName`, `driverPhoneNumber`, `vehicleId`, `vehicleName`, `vehiclePlate`.
- Related trip fields: `otherTrips`, `ringRoutes`.
- Stop status fields: `actualArrival`, `actualDeparture`, `delayInMin`, `eta`, `state`.

These fields are not relevant to the weekday schedule but rather the captured run:
- `delayInMin` (route-level)
-`firstStopTime`
- `hasActiveInstance`
- `isRingRoute`
- `ringId`
- `routeInstanceId`
- `routeInstanceState`
