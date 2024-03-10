- By Default @Controller is part of `spring-boot-starter`. But @RequestMapping, @RestController, ... are not
- Other annotations are implementations and part of `spring-boot-starter-web`
- If we use `spring-boot-starter-web` then internally it will download `spring-boot-start`. no need to explicitly mention in build.gradle

### @Controller Default Behavior:
  - Return the response with ResponseEntity<T> class
  - ResponseEntity<String> will be treated as text/html response
  - ResponseEntity<Pojo> will be treated as json response

### @RequestMapping Default Behavior:
  - Default Method is GET
  - Empty path value will be considered as root path of the controller

###  @RestController Default Behavior:
  - All the string return types are considered as text/html response
  - All the Collections/POJO return types are considered as JSON (By default **spring-boot-start-web** will have JSON conversion of POJOs)
  - To convert POJO to XML, we need to add jackson's xml conversion dependency

### Thymeleaf Template Engine Default Behavior:
Need to add `spring-boot-starter-thymeleaf` dependency, to use this. For easy HTML access with Controller, use Thymeleaf template engine. Its Default Behavior:
  - If @GetMapping/ RequestMapping returns String, it will be considered as HTML file name
  - By default, it can check the HTML files inside resources/templates folder. Otherwise, it will throw error

### Notes:
- Single controller can not have multiple endpoint/path with the same method
- Multiple controller can have same endpoint/path with the same method. 
- (Ex: NormalController -> GET '' & RestSpecificController -> GET '') If there is no controller path defined then the last defined endpoint will take precedence
- `<URL>/endponit/` & `<URL>/endpoint` are considered as different endpoints
- Any error thrown from controller will be treated as 500 & it will show Whitelabel Error Page
- To avoid getting Whitelabel Error page, implement `ErrorController` in the existing controller. Or have `@ControllerAdvice`. 
- Another way is `server.error.whitelabel.enabled=false`. But this will still return Error HTML page. like:
  ![](https://github.com/AmanKamani/SpringBootTopics/blob/2-Spring-Web/readme-files/error-without-whitelabel.png)
