**Types of Drivers  (ONMP)** 
  
      JDBC-ODBC Bridge  (ODBC drivers installed on each client machine)
      JDBC-Native API   (vendor-specific driver must be installed on each client machine)
      JDBC Middleware   (Proxy)
      JDBC Pure Java


Steps to connect through JDBC

        // Register the driver class         
        Class.forName("oracle.jdbc.driver.OracleDriver"); 
 
        //Creating connection
        Connection con=DriverManager.getConnection("jdbc:oracle:thin:@localhost:1521:xe","system","password");

        //Creating statement
        Statement stmt          = conn.createStatement(); 
        PreparedStatement pstmt = conn.prepareStatement(SQL);    // Dynamic Queries
        CallableStatement cstmt = conn.prepareCall (SQL);        //Stored Procedures


        //Executing queries
        ResultSet rs=stmt.executeQuery("select * from emp");


        boolean execute (String SQL)
        int executeUpdate (String SQL)
        ResultSet executeQuery (String SQL)

        //Closing connection
        con.close();  




**Why we use Class.forName(“oracle.jdbc.driver.OracleDriver”) while connecting to a DataBase?**

The basic idea behind using Class.forName() is to load a JDBC driver implementation, a (normal) JDBC driver must contain a static initializer that registers an instance of the driver implementation with java.sql.DriverManager:
JDBC drivers must implement the Driver interface, and the implementation must contain a static initializer that will be called when the driver is loaded. This initializer registers a new instance of itself with the DriverManager
