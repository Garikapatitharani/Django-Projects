<!-- VIEWSET -->
**ViewSet is a Class based view**

They combine the logic for multiple realtaed view into single class
designed to handle all CRUD
Create,Retrive,Update,Delete  Operations for a model/resource
Reduce code duplication by grouping similar view logic

<!-- Integration with routers -->
 code organization: Related operations are grouped together
 consitency: Standardized way to handle resources
 Reduced Boilerplate: Less repititive code
 Integration with Routers: Automatic URL Routing


**Viewset:**
This is a base class for all viewsets.
A ViewSet is a special type of view in Django REST Framework that combines multiple related views into a single class.

<!-- Normally, in Django you write: -->

one view for listing items
one view for showing a single item
one view for creating
one for updating
one for deleting
But with ViewSet, all these actions are written inside one class.

<!-- 👉 Why ViewSet? -->

Reduces repetitive code
Clean and organized
Automatically handles CRUD operations



<!-- 🔧 Types of ViewSets -->
1. ViewSet
Basic class — you must define all methods yourself.

Features:

1. Does NOT provide any default CRUD methods
2. You must define actions (list, retrieve, create, etc.) manually
3. Useful when you need full customization

<!-- Example: -->
from rest_framework.viewsets import ViewSet

class StudentViewSet(ViewSet):
    def list(self, request):
        return Response({"message": "List of students"})

    def retrieve(self, request, pk=None):
        return Response({"message": f"Student {pk}"})



2. GenericViewSet
Works with mixins (ListModelMixin, CreateModelMixin, etc.)

Features:

1. You combine mixins like ListModelMixin, CreateModelMixin
2. Allows partial automation
3. Best when you don’t need full CRUD

<!-- Example: -->
from rest_framework import viewsets, mixins
from .models import Student
from .serializers import StudentSerializer

class StudentGenericViewSet(mixins.ListModelMixin,
                            mixins.CreateModelMixin,
                            viewsets.GenericViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer



3. ModelViewSet (Most Common)
Provides all CRUD operations automatically:
list()
retrieve()
create()
update()
partial_update()
destroy()

<!-- Example: -->
from rest_framework import viewsets
from .models import Student
from .serializers import StudentSerializer

class StudentModelViewSet(viewsets.ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer



4. ReadOnlyModelViewSet
As the name says: Read Only
useful when you want to expode data without allowing modifications

Features:

1. Provides only two actions:
      1. list()
      2. retrieve()
2. Cannot create/update/delete
3. Useful for public data (e.g., Product Listing)

 <!-- Example: -->
from rest_framework import viewsets
from .models import Product
from .serializers import ProductSerializer

class ProductReadOnlyViewSet(viewsets.ReadOnlyModelViewSet):
    queryset = Product.objects.all()
    serializer_class = ProductSerializer






<!-- ROUTERS-->
A Router in DRF automatically creates URL routes for your ViewSets.
You don’t need to manually write URLs for list, retrieve, create, update, and delete — the Router handles everything.

<!-- 🔥 Why Use a Router? -->

Automatically generates URLs
Reduces repetitive code
Clean and maintainable
Works perfectly with ViewSets
Handles trailing slashes, lookup fields, etc.

<!-- 🔥 Types of Routers in DRF -->

Django REST Framework provides 3 main types of routers:

**1️⃣ DefaultRouter (Most Common)** Extends Simple Router

Features:

Automatically creates all CRUD URLs
Adds a root API page (Browsable API index)
Best for most projects

<!--  Example: -->
from rest_framework.routers import DefaultRouter
from .views import StudentViewSet

router = DefaultRouter()
router.register('students', StudentViewSet)


Generated URLs:
/students/
/students/{id}/



**2️⃣ SimpleRouter (very basic)**
Features:

Similar to DefaultRouter
Does NOT create the API root page
Clean, minimal URL patterns
Lightweight

<!-- ✔ Example: -->
from rest_framework.routers import SimpleRouter
from .views import StudentViewSet

router = SimpleRouter()
router.register('students', StudentViewSet)


Generated URLs:
/students/
/students/{id}/

(But no API root view)



**3️⃣ Custom Routers**

You can create your own router by extending SimpleRouter or DefaultRouter.

✔ Used when:
1. You want custom URL patterns
2. You want to override default route structure

<!--  Example: -->
from rest_framework.routers import SimpleRouter

class CustomRouter(SimpleRouter):
    routes = [
        # custom route structure
    ]
