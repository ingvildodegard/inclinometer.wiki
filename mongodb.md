* Brukte [mongodb cloud9 tutorial](https://docs.c9.io/setting_up_mongodb.html)
I Cloud9 Terminal, kjør: 
* $ mkdir data
* $ echo 'mongod --bind_ip=$IP --dbpath=data --nojournal --rest "$@"' > mongod
* $ chmod a+x mongod

I ny terminal, start mongodb ved å kjøre mongo

Tar her utgangspunkt i en database som heter dbname
* use dbname   (broker videre dbname)
* db.dbname.insert({item:"card", qty:321})
* db.dbname.find()

[Fra canteen wiki](https://github.com/Statoil-SA/canteen/wiki/MongoDB)