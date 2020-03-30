Open `Terminal` inside the `Enrolling.Infrastructure` folder and run the command bellow -

```shell
dotnet ef migrations add migration_name --startup-project ../Enrolling.API
```

New migrations classes should be created inside `Migrations` folder of `Enrolling.Infrastructure` project folder.