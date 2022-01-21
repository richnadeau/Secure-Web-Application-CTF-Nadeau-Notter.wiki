## OWASP Top 10

### #3 - [Injection](https://owasp.org/Top10/A03_2021-Injection/) 

This includes Cross-site Scripting, SQL Injection, and External Control of File Name or Path. Any application is vulnerable to this attack if the end user's supplied data is not filtered or validated by the application, dynamic queries are used directly in the interpreter, hostile data is being used to extract sensitive records via object-relational mapping search parameters, and the SQL or command contains the structure and data to make these dynamic queries, commands or stored procedures. 

To prevent or reduce the chances of getting breached by injection, using safe API is a good option as it avoids the interpreter altogether. Using positive server-side input validation can be helpful as well. For residual dynamic queries use the escape syntax for whatever interpreter is being used so that they cannot be successfully used. Lastly, using LIMIT and other SQL controls within queries to prevent a mass disclosure and extraction of record via SQL injection is a good idea as well.

**Scenarios**

An application uses untrusted data in the construction of the following vulnerable SQL call:

`String query = "SELECT \* FROM accounts WHERE custID='" + request.getParameter("id") + "'";`

An application’s blind trust in frameworks may result in queries that are still vulnerable:

`Query HQLQuery = session.createQuery("FROM accounts WHERE custID='" + request.getParameter("id") + "'");`

The attacker modifies the 'id' parameter in their browser to the following:

`http://example.com/app/accountView?id=' or '1'='1`

This will by pass any permissions as the last part (' or '1'='1`) is true and will be ran in the SQL database and retrieve the attacker the wanted sensitive data.

### #4 - [Insecure Design](https://owasp.org/Top10/A04_2021-Insecure_Design/) 

### #10 - [Server Side Request Forgery](https://owasp.org/Top10/A10_2021-Server-Side_Request_Forgery_%28SSRF%29/)
