## Data Migration
Imagine you have a bunch of data stored in one database, let's called it the old house. but now you want to move all that data to a new database which we'll call the new house(AWS).

well AWS DMS is like your moving service it helps to pack up all your stuff from the old house and safely transport it into the new house without breaking anything. 

AWS DMS support a bunch of different types of database like oracle, SQL Server, MySQL.

### What is AWS DMS?

AWS DMS is like a reliable moving service that helps you to migrate your data from  an old database to a new database in AWS, it takes care of all the heavy lifting, ensure that the data stays up to the date and keeps you informed along the way, it's like moving your belongings to a better and more modern house without any issue.




***




## What is cloud Migration?
<img width="552" alt="image" src="https://github.com/user-attachments/assets/a68666a6-6253-4dee-8c11-02e8a21576dd">

basically, if I am moving a virtual machine, database or any application from anywhere to my cloud environment than it is known as cloud migration.

> * I can transfer it from one cloud environment to another.
> * I can even transfer it from on premises to cloud environment both will be explained as migration.

### we have two types of migration
> 1. Hot migration 
> 1. cold migration

Suppose we have the virtual machine that I am using for the migrating purpose, if I'll turned OFF that virtual machine then it will be a cold migration but let's say my virtual machine is ON and i am trying to do the migration in that case, it will be termed as cold migration.

### which will be more beneficial to us?
so we **will be going with the cold migration** because when hot migration is in process then since my virtual machine is ON and i may process some data into it, and there might be a condition where I may lose the data, but going with cold migration then since my virtual machine is OFF, I will not be processing data so I will never lose that data.


### why migration is important?
<img width="556" alt="image" src="https://github.com/user-attachments/assets/acc999fe-2a73-4a17-a308-8a67533ba1e3">
<img width="558" alt="image" src="https://github.com/user-attachments/assets/913119f4-66ba-427c-867e-9ed867817a1f">
<img width="756" alt="image" src="https://github.com/user-attachments/assets/4a4754d7-f32c-4aa6-a373-19a53dcf060c">





***




## What is the process of Migration in AWS?
<img width="844" alt="image" src="https://github.com/user-attachments/assets/3a7fd130-64d9-4345-b255-b131d8db2f30">

let's Discuss 
### what is Migration Preparation and Business Planning?
before shifting our entire infrastructure  and our application on the cloud, we have to discuss and come to the conclusion what services we have to move in order to make this migration useful to us. else there might be a application which are not compatible with the cloud, there might be strategies which may not be in the favor of your business.

so you have to discuss all of these things before migrating and you have draw a business plan for that.

business plan contain what to move and services to run, which will be beneficial for our business.

In the first step we will be design deciding that what are the things to migrate will that be beneficial for my business organization or not.
In the second step I will decide that what strategy should i use if I have decided that these resources are to be migrated are they compatible or not



