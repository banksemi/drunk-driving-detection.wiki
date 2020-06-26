# How do you develop a new API?
The API code for user is stored in the /Project/API Server/api/ folder. Therefore, to create a new API, simply add a php file in the corresponding folder.

### Basic steps
First add the sentence below.

This serves to load the various modules required by the API.
```php
include_once("../index.php");
```


Then you need to specify the permissions of the API.
```php
APILevel::Need(APILevel::student);
```
If you want to create a non-login(guest) enabled API, you can use <code>APILevel::**guest**</code> instead of <code>APILevel::**student**</code>.

### Return API results

Now, when the corresponding PHP file code ends, the server automatically returns the information in <code>**$resultMessage**</code> value in JSON format.

So you need code that stores the results in <code>**$resultMessage**</code>.

# Example

## API that returns user information

### Requirements
- The API can be executed while logged in.
- The API reads the user's information and returns it.

```php
<?
    include_once("../index.php");
    APILevel::Need(APILevel::student);
    
    $user = UserInfo::GetInstance();
    $resultMessage->id = $user->id;
    $resultMessage->branch_name = $user->branch_name;
    $resultMessage->name = $user->name;
    
?>
```