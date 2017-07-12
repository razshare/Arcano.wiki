# HOW TO USE
1. [Download the source code](https://github.com/tncrazvan/JavaHttpServer) and create a new project using it
2. [Download](https://repo1.maven.org/maven2/com/google/code/gson/gson/2.8.1/gson-2.8.1.jar) and add **gson-2.8.1.jar**(or greater) to the project
3. Compile as JAR
4. Create YOUR project
5. Add **JavaHttpServer.jar** to your project
6. Import javahttpserver.JHS<br />
```java
import javahttpserver.JHS;
```
7. Import javahttpserver.JavaHttpServer<br />
```java
import javahttpserver.JavaHttpServer;
```
8. Define your **domain name**, your **http controllers** package, and your **websocket controllers** package<br />
```java
public static void main(String[] args) throws IOException, NoSuchAlgorithmException, ClassNotFoundException, SQLException {
        /*
            DOMAIN_NAME is your webserver domain.
        
            You can set this to 127.0.0.1 if you wish not to 
            make your server public yet.
        
            You can set this to 0.0.0.0 if you wish to allow 
            all ip addresses to access this server.
        */
        JHS.DOMAIN_NAME = "127.0.0.1";
        /*
            HTTP_CONTROLLER_PACKAGE_NAME defines in which package 
            the server will be looking for the http controllers.
        
            Controllers, as in Model View Controller (MVC), 
            are the classes which will interact directly with your clients.
        
            So if your package name is "testserver", then it means you should point
            this variable to "testserver.Controller.Http"
        */
        JHS.HTTP_CONTROLLER_PACKAGE_NAME = "testserver.Controller.Http";
        /*
            WS_CONTROLLER_PACKAGE_NAME defines in which package 
            the server will be looking for the web socket controllers.
        
            So if your package name is "testserver", then it means you should point
            this variable to "testserver.Controller.WebSocket"
        */
        JHS.WS_CONTROLLER_PACKAGE_NAME = "testserver.Controller.WebSocket";
        /*
            NOTE: Obviously you can choose to store your controllers anywhere you want.
            e.g: 
                JHS.HTTP_CONTROLLER_PACKAGE_NAME = "testserver.CatController.Meow";
                
            For this tutorial, however, we'll stick to the default values.
        */

```
9. Pass args to the listener<br />
```java
/*
            #If you wish to test your server outside the terminal 
            #using an autocompiler, like the ones provided by some IDEs, 
            #like netbeans and eclipse
            #you can allways create a custom String[4] and set
            #each value manually and pass it to the listener directly.
            #Like so:
            
            String[] tmp = new String[4];

            
            tmp[0] = "/Home/test_user/JavaHttpServerPublic";
        
            #If your intend to enable Secure Sockets, thus allowing HTTPS requests
            #you might want to set this to port "443"
            tmp[1] = "80";
            
            #This variable is the location of your secure certificate.
            #You can set the last two arguments if you want your server to listen for
            #HTTPS and WSS (WebSocket Secure) requests.
            tmp[2] = "/home/test_user/elk.test.net.jks";
            
            #This is the password of your certificate.
            #You set this when you create your certificate, so you better remember it!
            tmp[3] = "elktest";
            
            
            JavaHttpServer.listen(tmp);
        */
        
        JavaHttpServer.listen(args);
   }
```
<br /><br />
### The 4 arguments
The listener expects 1,2, or 4 arguments.<br /><br />

If the first argument alone is provided, the server listener will use the given directory as the root of the webserver and will serve resources from the given directory. At the same time the **port** will be set by default to 80. This also means that **HTTPS** requests will not be served.<br /><br />

If the first and the second arguments are given, the server will execute the same way as described above, with the exception that the second argument will be interpreted as the **port** to which the webserver will be listening to.<br /><br />

If only 3 arguments are provided, the server will throw an exception. The 4th argument is needed, as it's the password for the given certificate.<br /><br />

If all 4 arguments are provided the server will start listening on the provided port (you should set it to 443 as it's the standard port for HTTPS) and serve resources from the provided webserver root. Since it has been given a certificate and a password, if the details are correct, the server will listen for HTTPS requests.
<br /><br />
10. Compile your project to JAR<br />
11. [Download JavaHttpServerPublic](https://github.com/tncrazvan/JavaHttpServerPublic)<br />
12. Execute your server and feed it the directory which contains the JavaHttpServerPublic source code.<br />
`java -jar TestServer.jar /home/test_user/JavaHttpServerPublic 80`<br />
13. Done. Test your webserver.

***
# HOW TO CREATE A PAGE/CONTROLLER
We'll now create a welcome page for our new website.<br />
1. Create an html file **JavaHttpServer/view/Home/main.html** and write your welcome message using HTML
`<h1>Hello world</h1>`
`<p>welcome</p>`
2. Create a new class **testserver.Controller.Http.Home**, and serve the client with the **main.html** file.<br />
Like so:<br />
```java
package testserver.Controller.Http;

import com.google.gson.JsonObject;
import java.io.IOException;
import java.util.ArrayList;
import java.util.logging.Level;
import java.util.logging.Logger;
import javahttpserver.Http.HttpEvent;
import javahttpserver.Http.HttpInterface;


public class Home implements HttpInterface{

    /**
     *
     * @param e
     * @param args
     * @param post
     * @throws IOException
     */
    @Override
    public void main(HttpEvent e, ArrayList<String> args,JsonObject post)   {
        //Check if the request has been made through GET method
        if(e.getClientHeader().get("Method").equals("GET")){
            //No need to set the content type to html because 
            //javascript will parse the content as plain text anyway (more on this later)
            //e.setContentType("text/html");
            try {
                //send the file to the client
                e.sendFileContents("/view/Home/main.html");
            } catch (IOException ex) {
                Logger.getLogger(Home.class.getName()).log(Level.SEVERE, null, ex);
            }
        }else{
            //Respond with 404
            e.setHeaderField("Status", "HTTP/1.1 404 Not Found");
            e.flushHeaders();
        }
    }
    
}

```

3. Done. Your page is ready, you can visit it at _mydomain.com_**/Home**.

***
## @ character

As you can see the Home class acts as a controller for the **/Home** page.<br />
I am not going to discuss what is happening in background for this to work (not in this guide).<br /><br />

However, when the user requests the page /Home, in reality javascript will append the character **@** after the slash (**/**) character. So the browser really is requesting for **/@Home** instead of **/Home**.<br /><br />
The @ character identifies a controller.<br /><br />

### IMPORTANT: 
Every single request that fails to identify a controller (meaning it does not use the **@** character) will be served by default with the file **/index.html**.<br /><br />

# SOME JAVASCRIPT FUNCTIONS/CLASSES
There's mainly one core function on the client side which needs some attention in this tutorial.

### HttpEvent(uri,success, other, type, data)
```javascript
var e = new HttpEvent("/@Home",result=>{
   console.log("Server responded with:"+result);
});
e.run();
```
This class will create by default a XHR using the GET method (if not specified).<br />
_**uri:**_ defines the requested resource. In this case it asks for a controller called **Home**<br />
_**success:**_ is a callback function which returns a _result_ value. The _result_ value is the message sent by the server.<br />
_**other:**_ this object stores the callback functions of other listeners, like **uploadProgress** to keep track of the sent data, or **uploadComplete** to know exactly when the request is done sending the data.<br />
_**type:**_ defines the method<br />
_**data:**_ is an object which will be sent to the server **if the specified method is POST**.


### PostHttpEvent(uri,success,data,other)
```javascript
var e = new PostHttpEvent("/@Home",result=>{
   console.log(result);
},{"filename":"cat.jpg"});
```
This class is an alias for **HttpEvent(uri,success, other, "POST", data)**

# SOME JAVA METHODS
The **HttpEvent e** object is provided by every method of any controller.<br />
It offers a few methods which allows the programmer to respond to the client in different ways.
<br />

### void send(String value)
```java
e.send("hello world");
```
This method simply puts the _value_ into the buffer which will later be sent to the client.


### void sendFileContents(String filename)
```java
e.sendFileContents("/files/cat.jpg");
```
This method simply puts the contents of the file called _filename_ into the buffer which will later be send to the client.<br />
You still need to set the headers of the response correctly, for exanple you might want to set the **Content-Type** field of your header correctly before sending the file.

### void setContentType(String type)
```java
e.setContentType("text/html");
```
This method will set the Content-Type field of the header to _type_.<br />
**NOTE:** use this with **e.sendFileContents(String filename)** to provide the type of your content.

***

_These are just a few of the core methods provided, I'm only mentioning them here because there is no documentation available yet, so I thought I should throw in some methods to help you start off._

_We've only talked about HTTP requests so far, and we're not even done yet with those. We have yet to talk about cookies, sessions, buffers, and WebSockets ofcourse. If you find any bugs, please don't hesitate to submit an issue ticket on github._

_I'll start writting a public documentation some time soon. It will take a while, there are many things to discuss and review. If you are interested in this project, curious, and want to help writting the documentation please contact me at_ **tangent.jotey@gmail.com**