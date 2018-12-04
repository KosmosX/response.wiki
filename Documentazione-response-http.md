**Questo pacchetto è compatibile con Simfony, Laravel, Lumen, e PHP >=7.2**

Si basa su una delle libreria più utilizzate in php ovvero [**http-foundation**](https://symfony.com/doc/current/components/http_foundation.html#response).
Sono state implementate funzioni aggiuntive per la gestione delle risposte, permettendo al server, di gestire in modo facile ed efficiente:
* Risposte standard HTTP/1.1 con codice e content già di default
* Manipolare il content in modo dinamico e prestante (anche con standard REST)
* Aggiungere al content i link della risposta con standard HATEOAS
* Manipolare facilmente gli headers
* Generare facilmente etag(con un playload code.key.date codificato in base64)
* Gestire le conditional request confrontandole con la risposta
* (Laravel / Lumen) Trait da aggiungere ai modelli per mappare i links della risorsa

## Utilizzo

**With class costructor**

    use ResponseHTTP\Response\HttpResponse;
    $response = new HttpResponse('Content', 200, array('content-type' => 'text/html'));

**With class function**

    use ResponseHTTP\Response\HttpResponse;
    $response = new HttpResponse();
    return $response->data('Content', 200, array('content-type' => 'text/html'));

**Risposte standard** implementati dalla classe HttpResponse sono presenti nell'interfaccia [HttpResponseInterface.php](https://github.com/FabrizioCafolla/response-http/blob/master/src/Response/HttpResponseInterface.php)

**Metodi a disposizione** per la gestione della creazione della risposta e del suo oggetto

    withContent()  //Aggiunge al content un elemento
    withContents() //Aggiunge al content elementi  
    withLink()     //Aggiunge al content nell'array 'links':value con standard HATEOAS
    withLinks()    //Aggiunge al content della risposta l'array 'links':values con standard HATEOAS
    withHeader()   //Aggiunge un nuovo header alla risposta 
    withHeaders()  //Aggiunge nuovi headers alla risposta
    withData()     //Alias withContent per l'inserimento nel content della risposta l'array 'data':value
Queste funzioni sono implementate nella classe [BaseHttpResponse.php](https://github.com/FabrizioCafolla/response-http/blob/master/src/Response/BaseHttpResponse.php) per capire di quali parametri hanno bisogno

**Proprieta $original** è un array contente i valori originali della risposta, essi sono la rappresentazione del content, questo permette la gestione separata e avere un array chiave-valore che contiene i dati del content protetti e recuperabili attraverso la funzione `getOriginal()`

## Gestione delle Eccezzioni
È a vostra disposizione un handler per la gestione delle eccezioni, permettendo l'intercettazione dell'errore, e restituire una risposta leggibile dal client. Per registrarlo nella vostra applicazione vi basta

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

È possibile anche utilizzare una classe base per le vostre eccezioni [ErrorsException.php](https://github.com/FabrizioCafolla/response-http/blob/master/src/Response/Exceptions/ErrorsException.php)
     

## Response personalizzata
Per creare una propria risposta con metodi e funzioni personalizzate per le proprie esigenze ma continuare ad avere i vantaggi di questo pacchetto, basta creare una nuova classe

    namespace ...;

    use ResponseHTTP\Response\BaseHttpResponse; 

    class MyResponse extends BaseHttpResponse { 
        //your method 
    }
**Funzione dispatcher()** permette in modo molto semplice di inizializzare e la risposta (_per veder come utilizzarlo guardare [HttpResponse.php](https://github.com/FabrizioCafolla/response-http/blob/master/src/Response/HttpResponse.php)_)

## Esempi
    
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
    
 
