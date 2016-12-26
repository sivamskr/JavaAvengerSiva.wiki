
Why we use Class.forName(“oracle.jdbc.driver.OracleDriver”) while connecting to a DataBase?

The basic idea behind using Class.forName() is to load a JDBC driver implementation, a (normal) JDBC driver must contain a static initializer that registers an instance of the driver implementation with java.sql.DriverManager:


JDBC drivers must implement the Driver interface, and the implementation must contain a static initializer that will be called when the driver is loaded. This initializer registers a new instance of itself with the DriverManager
