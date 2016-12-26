
Struts 2 is pull MVC Type 2 architecture ( Data is displayed on jsp taken from central repository -valuestack)
Decreasing coupling with interceptors

Request Life Cycle (CMV)

    Request  -- >  Container (web.xml)  --> StrutsPrepareandExeceuteFilter (Front Controller) 

    Set Model values in Action & calling  execute()
    Action proxy (from Configuration Manager -struts.xml) gets details of interceptors and actions.

    ActionInvocation ----> Interceptor 1  ---> Interceptor2 ----> Action  ----> Interceptor2 ----> Interceptor1   ---->    ActionInvocation 

     value stack stores the data. OGNL is used to get data from value stack
     Render Response using getter methods


Our Job:
     
     Struts.xml, Action class execute method , Templates for view and Interceptors






create custom interceptor in struts 2

    1.Create an interceptor Class(implementing Interceptor interface) and defining intercept()
    2.Define the entry of interceptor in the struts.xml file

    Define <interceptor name>
    Use in action class of struts.xml <interceptor-ref name="defaultStack"></interceptor-ref> 