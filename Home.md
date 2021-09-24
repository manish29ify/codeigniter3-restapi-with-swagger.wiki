
## Welcome to the codeigniter3-restapi-with-swagger wiki! 

### [codeigniter3-restapi-with-swagger](https://github.com/manish29ify/codeigniter3-restapi-with-swagger) gives you flexibility of easy to deploy and hassle free swagger documentation without wasting time.


### Installation
clone source code in you server using command in terminal (first verify git cli installation) or you can directly download scouce code From Here.

`git clone https://github.com/manish29ify/codeigniter3-restapi-with-swagger.git
`

***

### Remaining Setup

`
1. Change base_url in file application/config/config.php
2. Change url in file application/controllers/openapi/openapi.server.php
3. In case you get error like "Class 'RestController' not found" then add below at the top of your controller file
include_once("./application/core/MY_Controller.php");`

