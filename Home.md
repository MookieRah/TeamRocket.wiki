Welcome to the TeamRocket wiki!

# Database related:

## Seeding:
The seeding is initiated from Webbsida.Models.ApplicationDbContext constructor, with this line:
Database.SetInitializer(new AgilaMetoderProjektDbInitializer());

### AgilaMetoderProjektDbInitializer.cs
1. To make the database recreate itself with fresh seeded data EVERY time you test the page, uncomment the line inheriting "DropCreateDatabaseAlways". (REMEMBER to close all open connections to the database, including open tabs with database-data!)
2. To make it recreate itself as above ONLY when the db-model changes, uncomment the line inheriting "DropCreateDatabaseIfModelChanges". The result of this is that you can persist data in the db between different test runs!

3. Feel free to change the amount of Profiles, Events and EventSignups (called EventProfiles in the code) being seeded by setting the respective integer, for example: var profiles = Builder<Profile>.CreateListOfSize(667).

### Seeded User-accounts
The accounts admin@admin.com/password and user@user.com/password is always seeded, with corresponding ASP.NET.IDENTITY ROLES. Their profiles will be any one of the randomly created.