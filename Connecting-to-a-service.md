The most basic way to use OData is by reflecting the data model. Reflection 
causes network activity so it must be enabled explicitly.

```python
from odata import ODataService
url = 'http://data.example.com/ProductDataService/'
Service = ODataService(url, reflect_entities=True)
```

During its init, `ODataService` will connect to the service, request its 
metadata document, parses the metadata and created Python classes automatically.
Lets assume that the example above would contain an EntitySet named _Products_.
The EntitySets are created as classes with their EntityType names, so the 
Products set will be available as `Product`.

```python
Product = Service.entities['Product']
```

_Product_ will then act like a normal Python class.

```python
new_product = Product()
new_product.name = 'Kettle, Black'
```