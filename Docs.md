# `searcher.WhooshSearcher(app: Flask = None)`
### `init_app(self, app: Flask)`
Initializes the searcher. This is called automatically by `__init__()`. 

### `get_index(self, obj: Model) -> FileIndex`
Gets the index for the given object, creating one if it does not exist already.

### `add_to_index(self, obj: Model)`
Indexes a database object.

### `remove_from_index(self, obj: Model)`
Removes a database object from the index.


# `mixin.SearchableMixin`
### `init_search(cls, searcher: WhooshSearcher, db: SQLAlchemy)`
Initializes the mixin. This should be done right after calling `WhooshSearcher(app)`. 

### `search(cls, field: str, term: str, **kwargs) -> tuple(Query, int)`
kwargs:
* `paged = False`
* `page = 1`
* `per_page = 10`
* `limit = None`

Searches the `field` of the model's index for the specified term. By default, returns all results, but the number of results can be limited with `limit`. If `paged = True`, `limit` will be ignored, and results will be paginated, according to `page` and `per_page`. Returns an SQLAlchemy query containing the results, as well as an integer representing the total number of results. 

### `reindex(cls)`
Indexes every entry in the table.