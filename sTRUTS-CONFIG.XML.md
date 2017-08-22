<?xml version="1.0" encoding="ISO-8859-1" ?>
<!DOCTYPE struts-config PUBLIC
          "-//Apache Software Foundation//DTD Struts Configuration 1.2//EN"
          "http://jakarta.apache.org/struts/dtds/struts-config_1_2.dtd">
<struts-config>
    <form-beans>
        <form-bean name="userLoginForm" type="Login.UserLoginForm" />
    </form-beans>
 
    <action-mappings>
        <action name="userLoginForm" path="/register1"
	type="Login.UserLoginAction" scope="request" validate="false">
	
			<forward name="failure" path="/login.jsp" />
			<forward name="success" path="/index.jsp" />
        </action>
    </action-mappings>
 
    <message-resources parameter="WEB-INF/src/java/resources/application.properties"/>
 
</struts-config>
