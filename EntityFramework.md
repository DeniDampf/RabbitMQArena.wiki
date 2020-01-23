https://www.entityframeworktutorial.net/efcore/entity-framework-core-console-application.aspx 

Database First:
https://www.codeproject.com/Articles/1209903/Getting-Started-with-Entity-Framework-Core-Databas

create from db im Package Manager:
Scaffold-DbContext "Data Source=localhost,1433;Initial Catalog=Stocktracer;User ID=sa;Password=Fakepassw0rd" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models/DB

update from db im Package Manager:
PM> Scaffold-DbContext "Data Source=localhost,1433;Initial Catalog=Stocktracer;User ID=sa;Password=Fakepassw0rd" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models/DB -force -t Stock
