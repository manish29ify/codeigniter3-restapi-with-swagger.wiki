##  Versioning

You can also use versioning by enabling it from config/routes.php

`$route['versioning'] = TRUE;`

By default it is set to

`$route['versioning'] = TRUE;`

After enabling versioning from config/routes.php you won't be able access your controller and its method without version in ULR.
Sample URL after enabling Versioning.

`
yourdomain.com/v1/controller_name/method_name
`

The supported version are from v1 to v99.


***

### Changes in Controller

1. Before make any changes in controller make sure you have enabled versioning from config/routes.php
2. Add version in your openapi doc path

  @OA\Get(

      path="/v1/posts"
  )
  
3. Rename your method name

   `public function post_v1_get()`


***

## Full example 

`
     
 /**
     * @OA\Get(
     *     path="/v1/posts",
     *     tags={"Posts"},
     *     @OA\Response(response="404", description="Not Found"),
     *     @OA\Response(response=200,description="Success"),
     * )
     */
    public function index_v1_get()
    {
       
    }
`