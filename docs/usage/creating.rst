Creating
========

.. _CSRF: https://en.wikipedia.org/wiki/Cross-site_request_forgery
.. _Requests: https://2.python-requests.org/en/master/

The create action executes the HTTP method POST which is usually protected by
CSRF_ and therefore you must make some effort to initialize your HTTP Session
to send POST requests acceptable by the remote server.

Let's assume you use the python library Requests_

.. code-block:: python

    import pyodata
    import requests

    SERVICE_URL = 'http://example.io/TheServiceRoot/'

    session = requests.Session()
    response = session.head(SERVICE_URL, headers={'x-csrf-token': 'fetch'})
    token = response.headers.get('x-csrf-token', '')
    session.headers.update({'x-csrf-token': token})

    theservice = pyodata.Client(SERVICE_URL, session)


Create an entity with a complex type property
---------------------------------------------

You need to use the method set which accepts key value parameters:

.. code-block:: python

    employee_data = {
        'FirstName': 'Mark',
        'LastName': 'Goody',
        'Address': {
            'HouseNumber': 42,
            'Street': 'Paradise',
            'City': 'Heaven'
        }
    }

    create_request = northwind.entity_sets.Employees.create_entity()
    create_request.set(**employee_data)

    new_employee_entity = create_request.execute()


or you can do it explicitly:

.. code-block:: python

    create_request = northwind.entity_sets.Employees.create_entity()
    create_request.set(
        FirstName='Mark',
        LastName='Goody',
        Address={
            'HouseNumber': 42,
            'Street': 'Paradise',
            'City': 'Heaven'
        }
    )

    new_employee_entity = request.execute()


Create an entity via a navigation property
------------------------------------------

You can create a child entity below a parent entity by navigating to the
navigation property first. The key of the parent entity is percent encoded in
the request path, so reserved characters (e.g. ``/``) in the key are handled
automatically.

.. code-block:: python

    # POST Customers%28%27ALFKI%27%29/Orders
    create_request = service.entity_sets.Customers.get_entity('ALFKI').nav('Orders').create_entity()
    create_request.set(OrderID=42)
    create_request.execute()


Encode OData URL Path
-------------------------------------------

By default the resource paths of requests are percent encoded. However if this is not what your API expects,
you can disable the encoding with the variable encode_path by setting it to False.

.. code-block:: python

   create_request = service.entity_sets.Customers.create_entity(encode_path=False)

With the default (``encode_path=True``) you pass the key in its raw,
human-readable form and the library encodes it exactly once, e.g. a key
``A/B`` is sent as ``Customers%28%27A%2FB%27%29``. On a navigation path
``encode_path`` also controls the encoding of the parent key. Set
``encode_path=False`` only if you have already percent encoded the key
yourself; otherwise the key is encoded a second time and ``%2F`` becomes
``%252F`` on the wire, which the server decodes back to the literal text
``%2F`` - a different key.

.. code-block:: python

   create_request = service.entity_sets.Customers.get_entity('%2FBAZ%2FFOO').nav('Orders').create_entity(encode_path=False)
