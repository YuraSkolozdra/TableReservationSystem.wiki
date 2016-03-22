1. Download and install **Microsoft SQL Server 2014 Express** and **Microsoft Server 2014 Management Studio** from https://www.microsoft.com/ru-ru/download/details.aspx?id=42299.
2. Download and install **Microsoft Visual Studio Community** from https://www.microsoft.com/ru-ru/download/details.aspx?id=48146.
3. Download source files of **Table Reservation System** project: https://github.com/YuraSkolozdra/TableReservationSystem.
4. Open **Microsoft Server 2014 Management Studio** and connect to server.
5. Open folder with TableReservationSystem project and go to **"TableReservationSystem/TRS/TRS.Database"**. Open files **"create.sql"**, **"insert.sql"**, **"procs.sql"** with **Microsoft Server 2014 Management Studio** and execute them(press **F5**) in sequence.
6. In project folder open solution **TableReservationSystem/TRS/TRS.sln** with **Microsoft Visual Studio Community**, after that at the right top side of the Visual Studio you can see Solution Explorer(or go View -> Solution Explorer), where find and open file **"app.config"**. In that file find `<add name="TRS_DB" providerName="System.Data.SqlClient" connectionString="Server=(localdb)\v11.0;Database=TRS;Trusted_Connection=True;" />` and change **connectionString** depends on your sql connection, for standart connection use templete: `Server=myServerAddress;Database=TRS;User Id=myUsername;
Password=myPassword;` and for trusted connection: `Server=myServerAddress;Database=TRS;Trusted_Connection=True;`
7. In the Solution Explorer right click on the TRS.Desktop.UI and choose "Set as StartUp Project".
8. Run the project(F5) and enter to system as one of such users:
 * Login: yurask, Password: 321qwe
 * Login: loki, Password: 321asd
 * Login: jtate, Password: 321zxc
9. Enjoy working with TRS.