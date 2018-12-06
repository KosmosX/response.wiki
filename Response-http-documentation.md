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

## Exceptions
To capture exceptions and return a consistent and correct error response to the client, you can use the [ResponseHTTP\Response\Exception\Handler](https://github.com/FabrizioCafolla/response-http/blob/master/src/Response/Exceptions/Handler.php) class, which handles exceptions and returns a json response to the client

     //Laravel or Lumen
     $this->app->singleton(
        \Illuminate\Contracts\Debug\ExceptionHandler::class,
        \ResponseHTTP\Response\Laravel\Exceptions\Handler::class
     )
     
     //PHP
     try {
        (new \ResponseHTTP\Response\Exceptions\Handler())->setExceptionHandler()
     } catch (\Exception $e) {
        //
     }
     
     //RESPONSE
     {
        'error': {
           'message': message value of exception,
           'code': code value of exception,
           'status_code': 4xx,
           'debug': {
              'file': ...,
              'line': ...,
              'trace': ...,    
        }
     }
     * the debug element will be included only if the value of RESPONSE_DEBUG is true in the .env file.
     ** the status_code element will be included only if the exception is of type HttpException, also the headers of the exception will be added to the answer

**ErrorsException class** allows to exclude exceptions by implementing methods for building the message and more. You can also use this class to extend your [ErrorsException.php](https://github.com/FabrizioCafolla/response-http/blob/master/src/Response/Exceptions/ErrorsException.php)

## Custom Response
To create your own answer class, with custom methods and functions, you just need to create a new class

    namespace ...;

    use ResponseHTTP\Response\BaseHttpResponse; 

    class MyResponse extends BaseHttpResponse { 
        //your method 
    }

**__preCostructor() function** it allows in a very simple way to initialize the answer to see how to use it to look at [HttpResponse.php](https://github.com/FabrizioCafolla/response-http/blob/master/src/Response/HttpResponse.php)

## Example
    
    $users = User::all();  //ex. with laravel
    return (new HttpResponse())->data($users)
    //RESPONSE
    {
       'data': {
          {'id':1,'name':'test}
          {'id':2,'name':'test2}   
          {'id':N,'name':'testN}      
       }
    }

    $users = User::all();  //ex. with laravel
    return (new HttpResponse())->errorBadRequest()
    //RESPONSE
    {
       'errors': 'Error Bad Request'
    }
    