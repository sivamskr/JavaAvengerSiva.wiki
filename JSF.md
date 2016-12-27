**JSF - What is?**

     event-driven    Component based framework

**Life Cycle**  **(RAP UI)**

		Restore view          (Builds view, wires event handlers and validators and stores in FacesContext instance)
		Apply request values  (uses decode method to extract its new value from the request )
		--- Process Events  ----               ***Render response***

		Process validation    (processes all validators registered on component )
		--- Process Events  ----               ***Render response***
          
		Update model values   (will update the bean properties corresponding to input )
		--- Process Events  ----               ***Render response***

		Invoke application    (application-level events, such as submitting a form )
		--- Process Events  ----               ***Render response***



JSF Version

      1.X
      2.X

JSF implementations

          Mojarra - Oracle's reference implementation (RI), standard part of e.g. WildFly
          MyFaces - Apache's alternative, standard part of e.g. TomEE

JSF component/utility libraries

		PrimeFaces  - component library, based on jQuery + jQuery UI
		OmniFaces  - utility library, compatible with any JSF component library
		RichFaces  - component library, based on jQuery + custom UI
		IceFaces  - component library, clone of PrimeFaces 2.x + some enhanced components
		Tomahawk - component library, basic extensions to standard JSF, e.g. tableless radio buttons
		Trinidad - component library, enhanced extensions to standard JSF + custom JS/ajax
		OpenFaces  - component library, based on custom JS/ajax + custom UI





Tags

        Core Tags
        <%@ taglib uri="http://java.sun.com/jsf/core" prefix="f"%> 
        HTML Tags 
        <%@ taglib uri="http://java.sun.com/jsf/html" prefix="h"%> 

How to Write

       
       <servlet-class> 
               javax.faces.webapp.FacesServlet  
                            </servlet-class> 
       Mark the values in faces-config.xml

       Write the navigation rules
		<from-outcome>login</from-outcome>
		<to-view-id>/main.jsp<to-view-id>
		</navigation-case>
		<navigation-case>

Managed Bean vs Backing Bean

As JSF is component based framework, all the UI elements are associated with a bean. 
A Backing bean can be anything that is referenced by a form.
A managed bean is a backing bean that has been registered with JSF (in faces-config.xml) and it automatically created (and optionally initialized) by JSF when it is needed


		
		FacesContext fc = FacesContext.getCurrentInstance();
		String id = (String) fc.getExternalContext().getRequestParameterMap().get("id");



What are difference tags in JSF

    Basic JSF Tags     h:inputText,h:selectBooleanCheckbox,h:selectManyCheckbox,h:commandButton
    Facelets Tags      Templates  <ui:insert ; define ; include ; composition
    Convertor Tags     f:convertNumber , f:convertDateTime ,  
                       implementing getAsObject() and getAsString() methods in  Converter 
    Validator Tags     f:validateLength , f:validateLongRange ,  f:validateRegex
                       Implement validate() in Validator 
    DataTable 

		<h:dataTable value="#{userData.employees}" var="employee"
		styleClass="employeeTable"
		headerClass="employeeTableHeader"
		rowClasses="employeeTableOddRow,employeeTableEvenRow">
		<h:column>    				
		   <f:facet name="header">Name</f:facet>    				
		   #{employee.name}
		</h:column>