built in serializer - custom serializer 
Django Rest Framework Model Serializers 
property
you can have more than one serializers.**
ingest data and clear data 
post data 
send data to the backend not just get data 

Enriched serializer data with instance attributes.
Explored multiple serializers for a model.

***
INGEST DATA WITH DJANGO REST FRAMEWORK VIEWS 
Serializers and Views! 

* Utilized request.data for POST requests.
* Validated data with serializers.
* Handled exceptions for invalid data.
* Demonstrated data ingestion and validation process.
* Emphasized the critical role of serializers and views in Django Rest Framework.

### Django Rest Framework Generics RetrieveAPIView 

- serialize the data 
a detail view will get one single item. 
**primary key**

CreateAPIView Overview: Inherits from generics.CreateAPIView in Django REST Framework.
queryset: Product.objects.all()
serializer_class: ProductSerializer
View Configuration: Define the view class, use as_view() in URLs without a trailing slash to avoid double slashes.
URL Configuration: Avoid adding a slash to path to prevent URL issues.
Client Testing: Use a Python client script to POST data, handle required fields with validation.

perform_create: Custom method in CreateAPIView for additional processing (e.g., assigning a user to a model instance).
Handle data assignments within perform_create using serializer.validated_data.

Different serializers for different user roles (e.g., admin users) and integrating Django signals

## Django Rest Framework Generics ListAPIView & ListCreateAPIView
ListAPIView - Used to display a list of all instances of a model. generics.ListAPIView. queryset and serializer_class.
ListCreateAPIView: -  Merges listing and creating functionalities. GET requests (to retrieve data) and POST requests (to create new instances
Streamlining: Instead of separate views for listing (ListAPIView) and creating (CreateAPIView), ListCreateAPIView


### Using Function based Views for Create Retrieve or List 




### Update API View & Destroy API View

## UpdateAPIView & DestroyAPIView
: Introduced as similar to ProductDetailView but utilizing different HTTP methods.
URLs Setup: Created separate URLs for **updating** and **deleting** products

Custom Perform Update -  Defined perform_update method to customize the update process

Instance Manipulation - Used .save() to handle instance changes after updating.

Update Process Testing: Validated the update functionality with put requests and tested changes.

HTTP Methods: Utilized PUT for updates and DELETE for removals.

**CRUD**: Completed CRUD operations: **Create, Retrieve, Update, Delete.**

### Mixins and Generic API View 

used Product Mix-in view , Django rest framework class based views
Integration and usage of various mixins 
modified class to handle POST requests for listing, aligning actions with HTTP methods.

### Session Authentication & Permisions

generic view
user authentication 
403 error vs 405 error 
custom user permissions 
token authentication 

### User and Group Permissions with DjangoModelPermissions 

Create Staff User: 
Register Model: Add Product to admin.
Incognito Testing: Simulate different user sessions.
Django Model Permissions: Enables user-specific access controls.
Add View Permission: Allows user to see, not edit, products.
Define Staff Editor Group: Group with specific product edit/add rights.
Assign Group to User: Grants additional permissions via group.
API Permission Check: Implement Django model permissions in API.
Modify Permissions: Adjust access rights as needed.
Custom Permission Need: Essential for refined access control.
HAD PROBLEMS IMPLEMENTING PRODUCTS IN THE DJANGO SESSION 

## Custom Permissions






## Token Authentication 
Add Token Authentication to Installed Apps:

Update your Django settings to include the rest_framework.authtoken app.
Run Migrations:

Execute the migrations command to set up the necessary database tables for token management.
Create Token Generation Endpoint:

Define a URL path for the obtain_auth_token view in your urls.py to allow token generation.
Integrate Token Authentication in Views:

Modify your API views to include TokenAuthentication in the authentication classes list.
Client Token Request:

Implement client-side logic to request tokens using the defined endpoint by providing valid user credentials.
Handle Tokens in Client Requests:

Store the received token and include it in the Authorization header for subsequent requests to protected endpoints.
Custom Token Authentication:

Optionally, create a custom token authentication class if you need to use a different keyword (like Bearer instead of Token).
Token Management:

Implement logic to handle token creation, deletion, and potentially token expiration for enhanced security.
Secure Password Handling:

Use secure methods (e.g., using getpass for password inputs) to avoid exposing raw passwords in your client code.
Periodical Token Cleanup:

Set up a mechanism (e.g., a cron job or using Celery) to periodically clean up expired or old tokens from the database.





## Default Django Rest Framework Settings



## Using Mixins for Permissions

