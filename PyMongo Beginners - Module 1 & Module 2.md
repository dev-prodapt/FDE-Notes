# PyMongo Beginners - Module 1 & Module 2 Cheat Sheet

## Module 1: Environment Setup & MongoDB Connection

### Key Components

| Component | Purpose |
|------------|---------|
| Python | Programming Language |
| PyCharm | IDE/Code Editor |
| MongoDB | NoSQL Database |
| PyMongo | Python Driver for MongoDB |

---

## Before You Begin

Prepare the following before starting the exercises:

1. Install Python 3 and add Python to the `PATH`.
2. Install PyCharm or use VS Code.
3. Install MongoDB Community Server and MongoDB Compass (or a MongoDB Atlas account).
4. Start the local MongoDB server.
5. Confirm that Python and MongoDB are available from the terminal.

### Useful Check Commands

```bash
# Python
python --version
py --version

# Pip
python -m pip --version

# MongoDB
mongod --version
mongosh --version
```

On Windows, MongoDB is commonly installed as a service. If it is not running, open a terminal as an administrator and run:

```bash
net start MongoDB
net stop MongoDB
```

For a virtual environment, run:

```bash
# Create the environment
python -m venv .venv

# Activate on Windows
.venv\Scripts\activate

# Activate on macOS/Linux
source .venv/bin/activate

# Install PyMongo inside the environment
python -m pip install pymongo
```

---

## Install PyMongo

```bash
python -m pip install pymongo
```

### Verify Installation

```python
import pymongo
print(pymongo.__version__)
```

---

## Connecting to MongoDB

### Local Connection

```python
from pymongo import MongoClient

client = MongoClient("mongodb://localhost:27017/")
```

### MongoDB Atlas Connection

Get the connection string from your Atlas cluster and replace the placeholders.
Do not share or commit passwords or connection strings containing credentials.

```python
from pymongo import MongoClient

uri = "mongodb+srv://<username>:<password>@<cluster-url>/"
client = MongoClient(uri)
```

### Verify Connection

```python
print(client.admin.command("ping"))
print(client.list_database_names())
```

If `MongoClient()` works but the `ping` or database-list command fails, first check:

- MongoDB or the MongoDB service is running.
- The port is `27017` for a local server.
- The Atlas username, password, cluster name, and IP access list are correct.
- No firewall or proxy is blocking the connection.
- The URI contains URL-encoded special characters in the password.

You can also set a short server-selection timeout while troubleshooting:

```python
client = MongoClient(
    "mongodb://localhost:27017/",
    serverSelectionTimeoutMS=5000
)
```

Always close the client when a script is finished:

```python
client.close()
```

---

## Create or Access a Database

```python
db = client["companyDB"]
```

MongoDB creates the database automatically when data is first inserted.

---

## Create or Access a Collection

```python
employees = db["employees"]
```

---

## MongoDB Hierarchy

```text
MongoClient
│
├── Database
│    ├── Collection
│    │      ├── Document
```

### MongoDB Shell Quick Commands

Open the shell with `mongosh`, then use:

```javascript
show dbs
use companyDB
show collections

db.employees.find()
db.employees.findOne({"name": "Sabari"})
db.employees.countDocuments({})
db.employees.insertOne({"name": "Alex", "age": 27})
db.employees.updateOne({"name": "Alex"}, {$set: {"age": 28}})
db.employees.deleteOne({"name": "Alex"})

db.employees.drop()
```

Use MongoDB Compass to view databases, collections, and documents visually.

### Sample Document

```json
{
    "name": "Sabari",
    "age": 30,
    "role": "Software Engineer"
}
```

---

## SQL vs MongoDB

| SQL | MongoDB |
|------|---------|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |

---

# Module 2: CRUD Operations & Queries

CRUD = Create, Read, Update, Delete

---

## CREATE Operations

### Insert One Document

```python
employees.insert_one({
    "name": "Sabari",
    "age": 30
})
```

### Insert Multiple Documents

```python
employees.insert_many([
    {"name": "John", "age": 25},
    {"name": "Mary", "age": 28}
])
```

### Inspect Insert Results

```python
result = employees.insert_one({"name": "Alex", "age": 27})
print(result.inserted_id)

result = employees.insert_many([
    {"name": "Sam", "age": 32},
    {"name": "Nina", "age": 29}
])
print(result.inserted_ids)
```

Each document receives an `_id` field containing an `ObjectId` when `_id` is not provided.

### Count Documents

```python
print(employees.count_documents({}))
print(employees.count_documents({"age": {"$gt": 25}}))
```

---

## READ Operations

### Find All Documents

```python
for doc in employees.find():
    print(doc)
```

### Find One Document

```python
employees.find_one({"name": "Sabari"})
```

### Find Using Filter

```python
employees.find({"age": 30})
```

### Sorting, Limiting, and Skipping

```python
from pymongo import ASCENDING, DESCENDING

employees.find().sort("age", ASCENDING)
employees.find().sort("age", DESCENDING)

employees.find().limit(5)
employees.find().skip(5).limit(5)
```

Combining methods is useful for paginated results:

```python
cursor = employees.find(
    {"age": {"$gte": 25}},
    {"name": 1, "age": 1, "_id": 0}
).sort("age", ASCENDING).limit(10)

for doc in cursor:
    print(doc)
```

---

## Query Operators

### Greater Than ($gt)

```python
employees.find({
    "age": {"$gt": 25}
})
```

### Less Than ($lt)

```python
employees.find({
    "age": {"$lt": 35}
})
```

### Between Two Values

```python
employees.find({
    "age": {
        "$gt": 25,
        "$lt": 35
    }
})
```

### IN Operator ($in)

```python
employees.find({
    "age": {"$in": [25, 30]}
})
```

Returns documents where age is 25 or 30.

### NOT IN Operator ($nin)

```python
employees.find({
    "age": {"$nin": [25, 30]}
})
```

Returns documents where age is not 25 or 30.

### Equal To ($eq) and Not Equal To ($ne)

```python
employees.find({"age": {"$eq": 30}})
employees.find({"age": {"$ne": 30}})
```

### Greater/Less Than or Equal To

```python
employees.find({"age": {"$gte": 25}})
employees.find({"age": {"$lte": 35}})
```

### Field Exists ($exists)

```python
employees.find({"country": {"$exists": True}})
employees.find({"country": {"$exists": False}})
```

### Pattern Match ($regex)

```python
employees.find({"name": {"$regex": "^A", "$options": "i"}})
```

The example matches names beginning with `A`, without case sensitivity.

### Combine Conditions

MongoDB combines fields with AND by default:

```python
employees.find({"age": {"$gte": 25}, "country": "India"})
```

Use `$and` or `$or` when multiple conditions need explicit grouping:

```python
employees.find({
    "$and": [
        {"age": {"$gte": 25}},
        {"age": {"$lte": 35}}
    ]
})

employees.find({
    "$or": [
        {"country": "India"},
        {"country": "USA"}
    ]
})
```

---

## Projections

Display only selected fields.

### Show Only Name

```python
employees.find(
    {},
    {
        "name": 1,
        "_id": 0
    }
)
```

Output:

```json
{
    "name": "Sabari"
}
```

---

## UPDATE Operations

### Update One Document

```python
employees.update_one(
    {"name": "Sabari"},
    {
        "$set": {
            "age": 31
        }
    }
)
```

### Update Multiple Documents

```python
employees.update_many(
    {},
    {
        "$set": {
            "country": "India"
        }
    }
)
```

### Common Update Operators

```python
# Increment a numeric value
employees.update_one(
    {"name": "Sabari"},
    {"$inc": {"age": 1}}
)

# Remove a field
employees.update_one(
    {"name": "Sabari"},
    {"$unset": {"country": ""}}
)

# Add a value to an array
employees.update_one(
    {"name": "Sabari"},
    {"$push": {"skills": "MongoDB"}}
)

# Remove a value from an array
employees.update_one(
    {"name": "Sabari"},
    {"$pull": {"skills": "MongoDB"}}
)
```

### Inspect Update Results

```python
result = employees.update_many(
    {"age": {"$gt": 25}},
    {"$set": {"active": True}}
)

print(result.matched_count)
print(result.modified_count)
```

Use `upsert=True` to insert a document only when no matching document exists:

```python
employees.update_one(
    {"name": "Taylor"},
    {"$set": {"age": 26}},
    upsert=True
)
```

---

## DELETE Operations

### Delete One Document

```python
employees.delete_one({
    "name": "John"
})
```

### Delete Multiple Documents

```python
employees.delete_many({
    "age": {"$lt": 20}
})
```

### Inspect Delete Results

```python
result = employees.delete_many({"age": {"$lt": 20}})
print(result.deleted_count)
```

### Delete All Documents

```python
employees.delete_many({})
```

### Drop a Collection

Dropping a collection removes the collection and all of its documents.

```python
employees.drop()
```

Be careful: delete and drop operations cannot be undone.

---

# Frequently Used Methods

```python
MongoClient()

insert_one()
insert_many()

find()
find_one()
find().sort()
find().limit()
find().skip()
count_documents()

update_one()
update_many()

delete_one()
delete_many()

list_database_names()
admin.command("ping")
drop()
```

---

# Frequently Used Operators

```python
$gt     # Greater Than
$lt     # Less Than
$gte    # Greater Than or Equal To
$lte    # Less Than or Equal To
$in     # Match Any Value
$nin    # Not In
$set    # Update Field
$inc    # Increase or decrease a numeric field
$unset  # Remove a field
$push   # Add a value to an array
$pull   # Remove a value from an array
$eq     # Equal To
$ne     # Not Equal To
$exists # Check Whether a Field Exists
$regex  # Match a Text Pattern
$and    # Match All Grouped Conditions
$or     # Match Any Grouped Condition
```

---

# Quick Revision

✅ Install PyMongo

```bash
pip install pymongo
```

✅ Connect to MongoDB

```python
client = MongoClient("mongodb://localhost:27017/")
```

✅ Create Database

```python
db = client["companyDB"]
```

✅ Create Collection

```python
employees = db["employees"]
```

✅ Insert

```python
insert_one()
insert_many()
```

✅ Read

```python
find()
find_one()
```

✅ Update

```python
update_one()
update_many()
```

✅ Delete

```python
delete_one()
delete_many()
```

✅ Query Operators

```python
$gt
$lt
$in
$nin
$gte
$lte
$eq
$ne
$exists
$regex
$and
$or
```

✅ Projection

```python
{"name": 1, "_id": 0}
```

✅ Sort, Limit, and Count

```python
employees.find().sort("age", 1)
employees.find().limit(5)
employees.count_documents({})
```

---

# Assignment Tips

1. Always import:

```python
from pymongo import MongoClient
```

2. Start MongoDB before running scripts.

3. Collections and databases are automatically created upon first insert.

4. Use projections to return only required fields.

5. Practice CRUD operations until syntax becomes familiar.

6. Use `count_documents()` to verify how many documents match a filter.

7. Inspect `inserted_id`, `matched_count`, `modified_count`, and `deleted_count` in assignment code.

8. Verify the result with `find_one()` after update or upsert operations.

9. Never use `delete_many({})` or `drop()` on a collection without confirmation.

10. Remember:

```text
Database → Collection → Document → Field
```