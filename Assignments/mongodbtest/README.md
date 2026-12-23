Windows PowerShell 5.1
Copyright (C) Microsoft Corporation. All rights reserved.

PS C:\Windows\system32> mongosh
Current Mongosh Log ID: 6b2a4f9fba34bb0170c72d8e
Connecting to:          mongodb://127.0.0.1:27017/?directConnection=true&serverSelectionTimeoutMS=2000&appName=mongosh+2.14.1
Using MongoDB:          9.0.4
Using Mongosh:          2.14.1
mongosh 2.14.4 is available for download: https://www.mongodb.com/try/download/shell

For mongosh info see: https://www.mongodb.com/docs/mongodb-shell/

------
   The server generated these startup warnings when booting
   2026-12-13T10:36:26.531+05:30: Access control is not enabled for the database. Read and write access to data and configuration is unrestricted
------

test> show dbs
Employee_Management    8.00 KiB
admin                 40.00 KiB
college               40.00 KiB
config               108.00 KiB
local                 68.00 KiB
test> use newdb
switched to db newdb
newdb> db.createCollection("NewDocument")
{ ok: 1 }
newdb> show collections
NewDocument
newdb> db.NewDocument.insertMany([
| | { name:'Krishna',age:20,rollno:506},
| | { name:'ghi',age:21,rollno:699},
| | { name:'xyz',age:20,rollno:734}
| | ])
| {
|   acknowledged: true,
|   insertedIds: {
|     '0': ObjectId('6b2a21960b15d3e53faed8f2'),
|     '1': ObjectId('6b2a21960b15d3e53faed8f3'),
|     '2': ObjectId('6b2a21960b15d3e53faed8f4')
|   }
| }
Uncaught:
SyntaxError: Unexpected token (2:0)

  1 | db.NewDocument.insertMany([
> 2 | | { name:'Krishna',age:20,rollno:506},
    | ^
  3 | | { name:'ghi',age:21,rollno:699},
  4 | | { name:'xyz',age:20,rollno:734}
  5 | | ])

newdb> db.NewDocument.insertMany([
|   { name: 'Aarav', age: 20, rollno: 701 },
|   { name: 'Diya', age: 21, rollno: 702 },
|   { name: 'Rohan', age: 20, rollno: 703 }
| ])
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6b2a52c7ba34bb0170c72d8f'),
    '1': ObjectId('6b2a52c7ba34bb0170c72d90'),
    '2': ObjectId('6b2a52c7ba34bb0170c72d91')
  }
}
newdb> db.NewDocument.find({ name: 'Aarav' })
[
  {
    _id: ObjectId('6b2a52c7ba34bb0170c72d8f'),
    name: 'Aarav',
    age: 20,
    rollno: 701
  }
]
newdb> db.NewDocument.find()
[
  {
    _id: ObjectId('6b2a52c7ba34bb0170c72d8f'),
    name: 'Aarav',
    age: 20,
    rollno: 701
  },
  {
    _id: ObjectId('6b2a52c7ba34bb0170c72d90'),
    name: 'Diya',
    age: 21,
    rollno: 702
  },
  {
    _id: ObjectId('6b2a52c7ba34bb0170c72d91'),
    name: 'Rohan',
    age: 20,
    rollno: 703
  }
]
newdb> db.NewDocument.updateOne(
|   { rollno: 701 },            
|   { $set: { age: 22 } }       
| )
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
newdb> db.NewDocument.deleteOne({ rollno: 703 })
{ acknowledged: true, deletedCount: 1 }
newdb>