_PHP APIs/Services_
## **Installation**
**composer** require goosapi/goosapi

***

## Example Routing
    /* Example Routing */

    $api = new goosapi();

    // http://localhost/goosapi/me/echo/13/toy?a=1
    $api->get("/me/echo/:id/:name", function($api, $id, $name) {

        $api->response()->submit([
            "id"  => $id,
            "name"  => $name,
        ]);
    });


    // http://localhost/goosapi/show/13/test?a=1
    $api->get("show/:id/:title", "\Goosapi\Dumb\Post");

    // http://localhost/goosapi/post/50?a=1
    $api->get("list/post/:id", "\Goosapi\Dumb\Post");

    $api->group("/v1", function($api) {
        $api->route("/post", "\API\Post", [
            "/list"         => "POST|OPTION", // /post/list
            "/read/:id"     => "GET", // /post/read/:id
            "list"          => "GET", // (list)/post
            "list/:id"      => "GET", // (list)/post/:id/ 
            "list/:id/name" => "GET", // (list)/post/:id/name
        ]);  
    });

## Routing dump
    $api->routing()->dump();

## ApiController 
    class Post extends ApiController 
    {
        public function onLoad(goosapi $api, $credentail)
        {
        }
  
        public function list()
        {
        }
    } 

## Credential Provider 
    use Goosapi\goosapi;

    class AuthCredentialProvider extends CredentialProvider
    {
        public function verify(goosapi $api)
        {  
            // TODO: verify here !! 

            $this->setCredential("user_id", "999999");   
    
            $database = [
                "connection_string" => "mysql:dbname={DatabaseName};host=127.0.0.1",
                "username"          => "{username}",
                "password"          => "{password}"
            ];
        
            $this->setCredential("database", $database);
        }
    }

    // Using Credential Provider with routing 
    $credentialProvider = new AuthCredentialProvider();
    $api->get("list/post/:id", "\Goosapi\Dumb\Post", $credentialProvider);

    
    

