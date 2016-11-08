Cloud Tools for Eclipse uses the standard [Eclipse Web Tools Project flow](http://www.oracle.com/technetwork/articles/entarch/eclipse-web-tools-platform-093378.html). 

#Running the project locally

1. Select the project in the Project Explorer or Package Explorer.
2. Open the context menu. (Right click or Ctrl-click)
3. Select Run As > Run on Server

    [[images/runasrunonserver.png]]

4. Select Manually define a new server.
5. For server type, pick Google > App Engine Standard

    [[images/runonserver.png]]

6. Click Finish.
7. Log messages will appear in the console as the server starts up. 
8. Eclipse opens its internal web browser on your application. You can also open 
   an external browser and navigate to [http://localhost:8080](http://localhost:8080).
   Either way, you'll see a static HTML page with a link to the servlet.

    [[images/helloappengine.png]]

#Debugging the project locally

Same as above, just select Debug As > Debug on Server instead of Run As > Run on Server. The server stops at any breakpoints you've set, and shows the Eclipse debugger view.

> **Warning**: Debugging multi-module projects is not supported. This isn't a common need; but it does mean that if you debug several projects in a row, you need to remove the first project from the server before trying to debug the second. 

#Changing the browser default

By default Eclipse opens links using its internal web browser. You can choose a different
browser via _Preferences > General > Web Browser_ and selecting _Use external web browser_.

