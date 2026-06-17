- npm ci: npm clean install. npm i comes with tcached packages. In order to remove previously installed cached pages, we cam use npm ci.
### **Prisma client** - Most of the queries happen through Prisma Client.
  - The primary Prisma library is going to give you most of the cli stuff and basic setup stuff.
  - The actual query happens through Prisma client.
  - Library that actually make queries to your db.
### **Prisma Migrations** 
  - When we make some changes to the schema, and the run the migration command with migration name, it is automatically going to generate SQL for us.
- For bigger services, we can use Prisma files to have respective models in respective files.
