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

**Creazione oggetto risposta**

    use ResponseHTTP\Response\HttpResponse;
    
    //Costruttore
    $response = new HttpResponse('Content', 200, array('content-type' => 'text/html'));

    //Senza costruttore, con metodo success 201
    $response = new HttpResponse();
    return $response->successCreated();

**Risposte standard** implementati dalla classe HttpResponse sono presenti nell'interfaccia [HttpResponseInterface.php](https://github.com/FabrizioCafolla/response-http/blob/master/src/Response/HttpResponseInterface.php)

**Metodi a disposizione** per la gestione della creazione della risposta e del suo oggetto

    $response->withContent()  //Aggiunge al content un elemento key:value
    ->withContents() //Aggiunge al content elementi  
    ->withLink()     //Aggiunge al content 'links':value con standard HATEOAS di default
    ->withLinks()    //Aggiunge al content più value nell'elemto 'links' (override disattivato di default)
    ->withHeader()   //Aggiunge un nuovo header alla risposta 
    ->withHeaders()  //Aggiunge nuovi headers alla risposta
    ->withData()     //Alias withContent per l'inserimento nel content 'data':value
Le funzioni sovrastanti sono implementate nella classe [BaseHttpResponse.php](https://github.com/FabrizioCafolla/response-http/blob/master/src/Response/BaseHttpResponse.php)

**Proprieta $original** è un array contente i valori originali della risposta, essi sono la rappresentazione del content, questo permette la gestione separata e avere un array chiave-valore che contiene i dati del content protetti e recuperabili attraverso la funzione `getOriginal()`. Inoltre è possibile recuperare il `$content` della risposta oppure la proprietà `$data`

     //Recupera la proprietà della risposta (puoi anche recuperare solo una o più key)
     ->getProperty()

     //Recupera la proprietà original (puoi anche recuperare solo una o più key)
     ->getOriginal()

     //Recupera la proprietà content della classe HttpFoundation\Response (puoi anche recuperare solo una o più key)
     ->getContent()

     //Recupera la proprietà data della classe HttpFoundation\JsonResponse (puoi anche recuperare solo una o più key)
     ->getData()

## Gestione delle Eccezzioni
Per catturare le eccezioni e restituire una risposta di errore coerente e corretta al client, puoi utilizzare la classe [ResponseHTTP\Response\Exception\Handler](https://github.com/FabrizioCafolla/response-http/blob/master/src/Response/Exceptions/Handler.php), che gestisce le eccezioni e restituisce una risposta json al client 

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
    *l'elemnto debug verrà incluso solo se nel file .env il valore di RESPONSE_DEBUG sarà true.
    **l'elemnto status_code verrà incluso solo se l'eccezione è di tipo HttpException, inoltre verranno aggiunti alla risposta anche gli headers dell'eccezione

**Classe ErrorsException** permette di gesitere le eccezioni implementando metodi per la costruzione del messaggio e altro. È inoltre possibile utilizzare questa classe per estendere le vostre eccezioni [ErrorsException.php](https://github.com/FabrizioCafolla/response-http/blob/master/src/Response/Exceptions/ErrorsException.php)
     

## Response personalizzata
Per creare una propria classe risposta, con metodi e funzioni personalizzate, vi basta creare una nuova classe

    namespace ...;

    use ResponseHTTP\Response\BaseHttpResponse; 

    class MyResponse extends BaseHttpResponse { 
        //your method 
    }

**Funzione __preCostructor()** permette in modo molto semplice di inizializzare la risposta (_per veder come utilizzarlo guardare [HttpResponse.php](https://github.com/FabrizioCafolla/response-http/blob/master/src/Response/HttpResponse.php)_)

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
    
 
