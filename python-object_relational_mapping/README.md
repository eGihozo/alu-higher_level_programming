# python-object_relational_mapping

I am working on a Python project that links Python and MySQL: first with
the `MySQLdb` module and SQL queries, then with the `SQLAlchemy` ORM,
where Python classes are mapped to tables.

| File | Description |
|------|-------------|
| `0-select_states.py` | Lists all states |
| `1-filter_states.py` | Lists states starting with N |
| `2-my_filter_states.py` | Filters states by name (with `format`) |
| `3-my_safe_filter_states.py` | Filters states by name, SQL injection safe |
| `4-cities_by_state.py` | Lists all cities with their state |
| `5-filter_cities.py` | Lists the cities of a state |
| `model_state.py` | `State` class linked to the table `states` |
| `7-model_state_fetch_all.py` | Lists all `State` objects |
| `8-model_state_fetch_first.py` | Prints the first `State` |
| `9-model_state_filter_a.py` | Lists states containing the letter a |
| `10-model_state_my_get.py` | Gets a state id by name |
| `11-model_state_insert.py` | Adds the state Louisiana |
| `12-model_state_update_id_2.py` | Renames the state with id 2 |
| `13-model_state_delete_a.py` | Deletes states containing the letter a |
| `model_city.py` | `City` class linked to the table `cities` |
| `14-model_city_fetch_by_state.py` | Lists all cities with their state |
