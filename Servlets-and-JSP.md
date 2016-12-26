Servlets 



JSP Tags (SE(E)D tags) : provides the ability to insert java code inside the jsp

      scriptlet tag      <%  java source code %>  
      expression tag     <%=  statement %>
      declaration tag    <%!  field or method declaration %>  


JSP Implicit Objects (ORRCASPPE)

     out (JspWriter) 
     request (HttpServletRequest )
     response (HttpServletResponse )
     config (ServletConfig )
     application (ServletContext )
     session (HttpSession )
     pageContext (PageContext) 
     page (Object)
     exception (Throwable)


JSP directives (TIP Directives) : tells the web container how to translate a JSP page into the corresponding servlet

    taglib directive      <%@ taglib
    include directive     <%@ include
    page directive        <%@ page 


JSP Standard Tag Library (JSTL) represents a set of tags to simplify the JSP development.

    <%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>  
