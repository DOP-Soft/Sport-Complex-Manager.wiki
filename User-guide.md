### System requirements:
* OS: Windows 7, 8, 8.1 or 10;
* [MS SQL Server Management Studio 2014](https://www.microsoft.com/en-US/download/details.aspx?id=42299);
* [Microsoft Visual Studio 2015](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx).

### Before using the "Sports Complex Manager" you should follow next steps:
1. Download latest build from _Code_ page(or clone project via git command: https://github.com/DOP-Soft/Sport-Complex-Manager.git);
2. Open solution in Visual Studio 2015;
3. Open MS SQL Server Management Studio 2014;
4. Open and run scripts in next order from _SportsComplex.Database_ directory(in Visual Studio):
   * create.sql
   * procs.sql
   * insert.sql
   * views.sql
5. If error has been occurred or you want to remove database later, you can run _drop.sql_ to remove all database objects. After that you should to **remove database** from SQL Server Management Studio manually - right click on database in Object Explorer/Databases and command "Delete";
6. Then correctly configure connection string in SportsComplex.DesktopUI\App.config. You can read more on this link http://www.connectionstrings.com/sqlconnection/;
7. Set project SportsComplex.DesktopUI as StartUp Project. For that you should go to solution, right click on the SportsComplex.DesktopUI project and click on "Set as StartUp Project";
8. After these steps you can finally run the solution - press F5(in debug mode) and CTRL+F5 for simple run.

**P.S.** Don't forget about default login data:
  * Login: admin
  * Password: superuser