
## Welcome to the codeigniter3-restapi-with-swagger wiki! 

### [codeigniter3-restapi-with-swagger](https://github.com/manish29ify/codeigniter3-restapi-with-swagger) gives you flexibility of easy to deploy and hassle free swagger documentation without wasting time.


### Installation
You can install this setup by following any of the two method

1. You can directly download scouce code From [Here](https://github.com/manish29ify/codeigniter3-restapi-with-swagger).
   after that 

`cd codeigniter3-restapi-with-swagger
`

`composer install
`



2. Clone source code in you server using command in terminal (first verify git cli installation) or 

`git clone https://github.com/manish29ify/codeigniter3-restapi-with-swagger.git
`

`cd codeigniter3-restapi-with-swagger
`

`composer install
`

***

### Remaining Setup

`
1. Change base_url in file application/config/config.php
2. Change url in file application/controllers/openapi/openapi.server.php
3. In case you get error like "Class 'RestController' not found" then add below at the top of your controller file
include_once("./application/core/MY_Controller.php");`

