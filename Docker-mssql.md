docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=Fakepassw0rd" -p 1433:1433 -d mcr.microsoft.com/mssql/server

According to
https://www.entityframeworktutorial.net/efcore/entity-framework-core-console-application.aspx
a db can be setup



`		protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
		{
			optionsBuilder.UseSqlServer(@"Server=servername;Database=SEVEN;Trusted_Connection=False;User Id=sa;password=bFakepassw0rd");
		}`