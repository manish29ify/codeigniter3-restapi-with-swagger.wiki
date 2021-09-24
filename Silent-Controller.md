The new feature **Silent Controller** in this setup is introduced to use method name directly without controller name in URL

Your URL will changes as shown in below

`yourdomain.com/v1/controller_name/method_name ==> yourdomain.com/v1/method_name`

### To use this feature you need to set below in config/routes.php

1. Add your method name in $route['bypass_methods'] array

 `$route['bypass_methods'] = ['Your_Method_Name'];`

2. Set your controller name in $route['hidden_controller']

  `$route['hidden_controller'] = 'Your_Controller_Name_Here';`



> Note: All the methods defined in $route['bypass_methods'] array should be present inside the controller defined in $route['hidden_controller']