Create a query object from the _Service_. Only the base EntitySets can be 
queried.

```python
query = Service.query(Product)
```

Entities can be retrieved from the _query object_ with `first()`, `all()` or 
just iterating through the object:

```python
first_object = query.first()
all_matching_objects = query.all()

for product in query:
    print(product.name)
```

## Limit, offset

The amount of results can be set with `limit`.

```python
items_per_page = 5
query = query.limit(items_per_page)
```

Likewise, the offset can be set with `offset`.

```python
pagenum = 3
query = query.offset(pagenum * items_per_page)
```

## Adding filters

```python
query = query.filter(Product.name == 'Kettle, Black')

date_limit = datetime.datetime(2009, 1, 1)
query = query.filter(Product.modified_date > date_limit)
```

## Ordering

```python
query = query.order_by(Product.id.desc())
```

## Expanding Navigation properties

Navigation properties can be eagerloaded to avoid excessive amount of queries. The data model must have the proper `NavigationProperty` set up. Reflected objects are set automatically.
```python
class ProductPart(MyBase):
    product_id = IntegerProperty('ProductID')

class Product(MyBase):
    parts = NavigationProperty('Parts', ProductPart, collection=True)

ProductPart.product = NavigationProperty('Product', Product, foreign_key='ProductID')
```

```python
query = Service.query(Product)
query = query.expand(Product.parts)

for product in query:
    # Accessing parts does not trigger extra queries now
    for part in product.parts:
        # do something
```

## Getting raw values

The query object can return raw values when requested with `select()`.

```python
>>> query = query.select(Product.id, Product.name)
>>> query.first()
{'ProductID': 1, 'ProductName': 'Kettle, Black'}
```
