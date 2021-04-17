### Root Cause - Page Components/Web Elements
The main cause of debugging slowness in IntelliJ is that it uses toString() on the object to display information in the debugger.  However, for Page Components/Web Elements this will bind the element which if the variable is not displayed will extremely slow down the debugger.

### Solution to speed up gathering Page Components/Web Elements debug information
By adding custom Java Type Renderers for Page Components/Web Elements which do not bind the element this can be prevented.
1. Go to File > Settings
1. Go to Build, Execution, Deployment > Debugger > Data Views > Java Type Renders
1. Add a Page Component Renderer with following:
![intellij-page-component-renderer](https://user-images.githubusercontent.com/16737173/115119479-861df680-9f76-11eb-8450-924781837774.png)
1. Click Apply
1. Add a Web Element Renderer with following:
![intellij-web-element-renderer](https://user-images.githubusercontent.com/16737173/115119490-9635d600-9f76-11eb-800a-e956d73a2d2c.png)
1. Click Apply
