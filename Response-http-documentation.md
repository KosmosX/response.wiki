**This package is compatible with Simfony, Laravel, Lumen, and PHP> = 7.2**

It is based on one of the most used library in php that is [**http-foundation**](https://symfony.com/doc/current/components/http_foundation.html#response). Additional functions for managing responses have been implemented, allowing the server to manage easily and efficiently:

* Standard HTTP / 1.1 responses with code and content already by default
* Manipulate content dynamically and lending (even with REST standard)
* Add links to the content with the HATEOAS standard
* Manipulate the headers easily
* Easily generate etag (with a code-based playload code.key.date in base64)
* Manage the conditional requests by comparing them with the answer
* (Laravel / Lumen) Trait to add to models to map resource links

## Use

**Creating response object**

    use ResponseHTTP\Response\HttpResponse;
    
    //Costuctor
    $response = new HttpResponse('Content', 200, array('content-type' => 'text/html'));

    //Without costructor
    $response = new HttpResponse();
    return $response->successCreated();

**Standard responses** implemented by the HttpResponse class are present in the [HttpResponseInterface.php](https://github.com/FabrizioCafolla/response-http/blob/master/src/Response/HttpResponseInterface.php) interface

** Methods available ** for managing the creation of the response and its object

    $response->withContent()  //Adds a key: value element to the content
    ->withContents() //Adds a key: value elements to the content
    ->withLink()     //Adds to the content 'links': value with default HATEOAS standard
    ->withLinks()    //Add more value to the content in the 'links' element (override disabled by default)
    ->withHeader()   //Add a new header to the response
    ->withHeaders()  //Add a new headers to the response
    ->withData()     //Alias withContent for inclusion in the content 'data': value
The above functions are implemented in the [BaseHttpResponse.php](https://github.com/FabrizioCafolla/response-http/blob/master/src/Response/BaseHttpResponse.php) class

**$original property** is an array containing the original values of the response, they are the representation of the content, this allows the separate management and have a key-value array that contains the content data protected and recoverable through the `getOriginal()`. You can also retrieve the `$content` of the response or the`$data` property

     //Get the response property (you can also recover only one or more keys)
     ->getProperty()

     //Get the response original (you can also recover only one or more keys)
     ->getOriginal()

     ////Get the response content from HttpFoundation\Response class (you can also recover only one or more keys)
     ->getContent()

     ////Get the response content from HttpFoundation\JsonResponse class (you can also recover only one or more keys)
     ->getData()
