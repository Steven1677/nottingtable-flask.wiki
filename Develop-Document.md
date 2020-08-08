Welcome to the nottingtable-flask wiki!

This documentation is aimed at explaining the structure of nottingtable-flask.

# Modules Overview
1. api
2. crawler
3. front_page

## api Module
api Module is designed to handle all the connections to `/api/*`. Currently, 4 paths under `/api` can be reached.

### `GET /individual/<format_type>?id=&group=&force-refresh=`
1. `format_type` is required. It should only be `json` or `ical`. No third value is acceptable.
2. `id` and `group`: **at least one** para should be provided. If both are provided, `group` will be omitted.
3. `id` stands for student ID for year 2-4 students, group stands for year 1 student group name.
4. `force-refresh` is optional. If this value is provided, the server will crawl the individual course page again and refresh the cache in the database.

### `GET /plan/<format_type>?plan=&force-refresh=`
Exact same as `individual` part, but the target is Master students, who get their course list via plans.

`plan` stands for plan ID.

### `GET /activity?name=`
1. `name` is required. 
2. This API is aimed at query courses via activity name.
3. Due to hot-update strategy, the accuracy of this API will not be guaranteed.

### `GET /module?name=`
1. `name` is required.
2. This API is aimed at query courses via module name.
3. Due to hot-update strategy, the accuracy of this API will not be guaranteed.
