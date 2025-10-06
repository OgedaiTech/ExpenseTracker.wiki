Add Migration

* `dotnet ef migrations add Initial -c ExpenseDbContext -p ./ExpenseTracker.Expenses.csproj -s ../../ExpenseTracker.WebAPI/ExpenseTracker.WebAPI.csproj -o .//Data/Migrations`

Update Migration
* dotnet ef database update --connection "Host=localhost;Port=53096;Username=postgres;Password=h-HhSCtzy{0qd}kHnwZNYk;Database=ExT" -s ../../ExpenseTracker.WebAPI/ExpenseTracker.WebAPI.csproj