PostgreSQL JDBC là một driver phổ biến dùng để kết nối tới PostgreSQL. Khác với các driver khác như psqlODBC, PHP, python của PostgreSQL. JDBC sử dụng protocol mở rộng ()

```java
import java.sql.*;

public class testpg {

	public static void main(String[] args) throws SQLException {
		
		String host="localhost";
		String port="9605";
		String dbname="testdb";
		String user="postgres";
		String pass="postgres";
		String dburl = "jdbc:postgresql://"+host+":"+port+"/"+dbname+"?loggerLevel=OFF";
		Connection conn = null;
		Statement stmt = null;
		PreparedStatement pstmt = null;
		ResultSet ret = null;
		
		try{
			conn = DriverManager.getConnection(dburl, user, pass);
			
			// prepare query to get oid from relation name
			pstmt = conn.prepareStatement("select oid,relname from pg_class where relname = ?;");
			
			stmt = conn.createStatement();
			stmt.executeUpdate("drop table if exists testpg_db;");
			stmt.executeUpdate("create temp table testpg_db as select generate_series(1,5) as id;");
			
			// test prepareStatement
			pstmt.setString(1,"testpg_db");
			ret = pstmt.executeQuery();
			while(ret.next()){
				System.out.println("relation name: "+ret.getString("relname") + ", oid: "+ret.getInt("oid"));
			}
			ret.close();
			
			// test Statement
			ret = stmt.executeQuery("select id from testpg_db");
			while(ret.next()) {
				System.out.println("value: "+ret.getInt("id"));
			}
			
			System.out.println("done.");
		}catch(SQLException ex){
			ex.printStackTrace();
		}finally {
			if (ret != null) {
				ret.close();
			}
			if (stmt != null) {
				stmt.close();
			}
			if (pstmt != null) {
				pstmt.close();
			}
			if (conn != null) {
				conn.close();
			}
		}
	}
}
```
```
>ls
postgresql-42.2.1.jar  testpg.java

>set CLASSPATH=;.\postgresql-42.2.1.jar

>javac testpg.java

>java testpg
relation name: testpg_db, oid: 242713
value: 1
value: 2
value: 3
value: 4
value: 5
done.

D:\temp\tmp\testjava>
```