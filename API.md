RLQTH has a JSON API that lets you integrate querying for locator to your applications. Below is the documentation of available API endpoints and their input/output specifications.

## Locator from address

* Endpoint: /api/address
* HTTP Method: POST
* Input parameters:

    address - the address to query for locator with. It is a string passed to OpenStreetMap' s Nominatim service and has a format common to map queries.

* Output:

<pre>
   {  
        "address_location": {  
            "id": <object' s ID in database>,  
            "address": <initial address string>,  
            "latitude": <decimal latitude>,  
            "longitude": <decimal longitude>,  
            "locator": <computed Maidenhead (QTH) locator, as string>  
        }  
    }
</pre>

## Locator from IP address

## Locator from latitude and longitude