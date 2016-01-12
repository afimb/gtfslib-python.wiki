## The `DAO` facade

All interaction with the library is done through a DAO facade (data access object).

To create a DAO object, you should give an optional database to operate on. If no database is provided, the data will be loaded to memory (so will not be saved to disk of course).

```python
from gtfslib.dao import Dao
# If db.sqlite exists, use it. Otherwise create a new one.
dao = Dao("db.sqlite")
````

If a simple filename is given, SQLite is assumed. In order to use other databases (PostgreSQL), use something like `"postgresql://gtfs@localhost/gtfs"` as parameter.

## Loading GTFS data

To load a GTFS into the database, normalizing it (conversion of calendars, trips, stop times, frequencies...):

```python
dao.load_gtfs("mygtfs.zip")
```
In order to load multiple GTFS at the same time, you need to provide a unique ID (here 'sncf'):

```python
dao.load_gtfs("sncf.gtfs.zip", feed_id="sncf")
```

To delete an entire feed and all attached objects (safe to use when the feed does not exists), or to reload again on top of previous data:

```python
dao.delete_feed("sncf")
```

## Basic data access

Once the data is loaded, you can access objects to work on, for example a single object via it's ID (here route ID 'R1' from the default feed):

```python
route = dao.route('R1')
print(route)
```

Or a list of all objects (here a list of all stops of all feeds):

```python
for stop in dao.stops():
	print(stop.stop_name)
```

The list of access functions is:

* `feed(feed_id)` - Get a feed given a feed ID
* `feeds()` - List all feeds

TODO - complete this list.

## Filtering data

Each object list can be filtered, returning only objects corresponding to some criteria, for example:

```python
gares = dao.stops(fltr=Stop.stop_name.ilike("%gare%"))
```

## Linked objects and pre-fetching

Linked objects are "transparently" accessible via fields (for example: `route.trips`).
If they are not pre-loaded during the initial query, they will be lazily loaded at the time of first-access.

```python
for route in dao.routes(fltr=Route.route_type == Route.TYPE_BUS):
	# The following will issue a SELECT per route:
	print(len(route.trips))
```

You can say which data to pre-fetch. The same query, here pre-fetching route trips (a total of TWO selects only):

```python
for route in dao.routes(..., prefetch_trips=True):
	# Trips are pre-loaded
	print(len(route.trips))
```

## Batching

For processing a large quantity of data, you can batch them (available only for stops, trips and stoptimes). The following will transparently issue a new SELECT every 1000 trips:

```python
for trip in dao.trips(batch_size=1000):
	... do something with trip ...
```

## Complex queries

TODO

## Debugging SQL queries

To debug the SQL statements that are performed in the back, set `sql_logging=True` in the DAO constructor:

```python
dao = Dao(..., sql_logging=True)
```
It's a bit verbose, but it can be helpful to trace down performance issues (notably when objects are being loaded and by how many queries). See the chapter on eager loading (pre-fetching) for more information.