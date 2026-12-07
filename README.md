# AirBnB_clone_v4

**The fourth stage of the ALX Software Engineering AirBnB clone: a dynamic front end (`web_dynamic/`, jQuery calling the REST API) served by Flask on top of the console, models, MySQL/file storage and the `api/v1` API.**

## What it does

- `console.py` is a command interpreter to create, show, list, update and destroy the AirBnB objects.
- `models/` holds the classes and two storage engines: `FileStorage` (JSON) and `DBStorage` (SQLAlchemy / MySQL), chosen by `HBNB_TYPE_STORAGE`.
- `api/v1/` is a Flask REST API (blueprint prefix `/api/v1`) with JSON responses and CORS.
- `web_dynamic/` renders the AirBnB page with Jinja templates and loads data from the API with JavaScript.
- `web_flask/` and `web_static/` contain the earlier template-only and static-HTML stages.

## Project layout

| Path | Description |
|------|-------------|
| `console.py` | Command interpreter |
| `models/` | `BaseModel`, `State`, `City`, `Amenity`, `User`, `Place`, `Review` |
| `models/engine/` | `file_storage.py` and `db_storage.py` |
| `api/v1/app.py` | Flask API application |
| `api/v1/views/` | Endpoint modules: `index`, `states`, `cities`, `amenities`, `users`, `places`, `places_reviews`, `places_amenities` |
| `web_dynamic/` | Flask apps `0-hbnb.py` to `4-hbnb.py`, `100-hbnb.py`, `101-hbnb.py`, with matching templates and `static/scripts/` JavaScript |
| `web_flask/` | Flask apps `0-hello_route.py` to `10-hbnb_filters.py` with templates |
| `web_static/` | Static HTML/CSS pages |
| `0-setup_web_static.sh`, `1-pack_web_static.py`, `2-do_deploy_web_static.py`, `3-deploy_web_static.py` | nginx setup and Fabric packing/deploy scripts |
| `setup_mysql_dev.sql`, `setup_mysql_test.sql` | Create the dev and test MySQL databases and users |
| `tests/` | `unittest` suites for the console, models and both storage engines |

## Console commands

Supported commands: `create <class> [<key>=<value> ...]`, `show <class> <id>`, `destroy <class> <id>`, `all [<class>]`, `update <class> <id> <attribute> "<value>"`, `help`, `quit` and `EOF`.

## API endpoints

All routes are prefixed with `/api/v1`.

| Resource | Endpoints |
|----------|-----------|
| Status | `GET /status`, `GET /stats` |
| States | `GET /states`, `GET /states/<state_id>`, `POST /states`, `PUT /states/<state_id>`, `DELETE /states/<state_id>` |
| Cities | `GET /states/<state_id>/cities`, `POST /states/<state_id>/cities`, `GET /cities/<city_id>`, `PUT /cities/<city_id>`, `DELETE /cities/<city_id>` |
| Amenities | `GET /amenities`, `GET /amenities/<amenity_id>`, `POST /amenities`, `PUT /amenities/<amenity_id>`, `DELETE /amenities/<amenity_id>` |
| Users | `GET /users`, `GET /users/<user_id>`, `POST /users`, `PUT /users/<user_id>`, `DELETE /users/<user_id>` |
| Places | `GET /cities/<city_id>/places`, `POST /cities/<city_id>/places`, `GET /places/<place_id>`, `PUT /places/<place_id>`, `DELETE /places/<place_id>`, `POST /places_search` |
| Reviews | `GET /places/<place_id>/reviews`, `POST /places/<place_id>/reviews`, `GET /reviews/<review_id>`, `PUT /reviews/<review_id>`, `DELETE /reviews/<review_id>` |
| Place amenities | `GET /places/<place_id>/amenities`, `POST /places/<place_id>/amenities/<amenity_id>`, `DELETE /places/<place_id>/amenities/<amenity_id>` |

## Web pages

Each `web_dynamic/<n>-hbnb.py` serves one page at `/<n>-hbnb` on port 5000 (for example `/0-hbnb`, `/4-hbnb`, `/101-hbnb`). The page scripts call the API at `http://localhost:5001/api/v1`, so the API must be running on port 5001 for the dynamic features to work. The `web_flask/` apps listen on port 5000 and serve routes such as `/states_list`, `/cities_by_states`, `/states`, `/states/<id>` and `/hbnb_filters`.

## Configuration

| Variable | Used by | Meaning |
|----------|---------|---------|
| `HBNB_TYPE_STORAGE` | models | `db` selects `DBStorage`, anything else selects `FileStorage` |
| `HBNB_MYSQL_USER` | `DBStorage` | MySQL user, e.g. `<user>` |
| `HBNB_MYSQL_PWD` | `DBStorage` | MySQL password, e.g. `<password>` |
| `HBNB_MYSQL_HOST` | `DBStorage` | MySQL host, e.g. `localhost` |
| `HBNB_MYSQL_DB` | `DBStorage` | Database name, e.g. `<database>` |
| `HBNB_ENV` | `DBStorage` | Environment flag, e.g. `dev` or `test` |
| `HBNB_API_HOST` | `api/v1/app.py` | Host to bind, e.g. `0.0.0.0` (Flask defaults to `127.0.0.1` if unset) |
| `HBNB_API_PORT` | `api/v1/app.py` | Port to bind, e.g. `5001` (Flask defaults to 5000 if unset) |

## Run it locally

Requires Python 3, Flask, `flask_cors`, `flasgger` (imported by `api/v1/views/places.py`), and for database storage SQLAlchemy and a MySQL driver.

```bash
# Console
./console.py
echo "all" | ./console.py

# API (port 5001 matches the front-end scripts)
HBNB_TYPE_STORAGE=db HBNB_MYSQL_USER=<user> HBNB_MYSQL_PWD=<password> \
HBNB_MYSQL_HOST=localhost HBNB_MYSQL_DB=<database> \
HBNB_API_HOST=0.0.0.0 HBNB_API_PORT=5001 python3 -m api.v1.app

# Dynamic front end, in a second shell (same storage variables)
python3 -m web_dynamic.0-hbnb

# Tests
python3 -m unittest discover tests
```

Note: `places.py` references `swag_from` YAML files under `api/v1/views/documentation/`, which is not in the repository.

## Authors

- Tewodros Atirsaw Awedew
- Belete Lakachew
- Christian Wondeson
- Joann Vuong
- Bereket Zelalem
