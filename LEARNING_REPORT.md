# MongoDB Backend Developer – 100 Interview Questions

## MongoDB Fundamentals

* [What is MongoDB?](#MongoDB)
* [What is the difference between MongoDB and relational databases?](#MongoDB_relational_databases)
* [What is BSON?](#BSON)
* [What is a document in MongoDB?](#document_in_MongoDB)
* [What is a collection?](#collection)
* [What is the `_id` field?](#_id_field)
* [What are the main components of MongoDB architecture?](#MongoDB_architecture)
* What are the limitations of MongoDB?


## Collections

* [How do you create,lista and drop collection?](#create_list_drop)
* [What is a capped collection?](#capped_collection)
* [What are the differences between capped and normal collections?](#capped_normal)
* [How do you rename a collection?](#rename_collection)
* [How do you check collection statistics?](#collection_statistics)
* [How do you validate a collection?](#validate_collection)
* [How do you check if a collection exists?](#collection_exists)

---

## CRUD Operations

* [How do you insert a document?](#insert_document)
* [How do you find documents in a collection?](#find_documents)
* [How do you find a single document?](#find_single_document)
* [How do you update a document?](#update_document)
* [How do you replace a document?](#replace_document)
* [How do you delete a document?](#delete_document)
* [What is the difference between update and replace?](#update_replace)


## Querying Documents

* [How do you filter documents using conditions?](#filter_documents_using_conditions)
* [How do you use comparison operators?](#comparison_operators)
* [How do you use logical operators?](#logical_operators)
* [How do you query nested documents?](#query_nested_documents)
* [How do you query array elements?](#query_array_elements)
* [How do you sort query results?](#sort_query_results)
* [How do you limit query results?](#limit_query_results)
* [How do you skip documents?](#skip_documents)
* [How do you count documents?](#count_documents)
* [How do you check if a field exists?](#exists)

## Aggregation

* [What is aggregation in MongoDB?](#aggregation_MongoDB)
* [What is the aggregation pipeline?](#aggregation_pipeline)
* [What is the `$match` ,`$group` ,`$project` ,`$sort` ,`$limit` ,`$lookup` and `$unwind` stage?](#stage)
* [How do you perform aggregation on arrays?](#perform_aggregation)


## Indexes

* [What is an index in MongoDB?](#index_MongoDB)
* [Why are indexes used?](#why_indexes)
* [How do you create an index and compound index?](#compound_index)
* [How do you view indexes in a collection?](#view_indexes)
* [How do you drop an index?](#drop_index)
* [What is a unique, text, sparse and TTL index?](#types_indexes)

---

## Data Modeling

* [What is data modeling in MongoDB?](#modeling)
* [What is embedding?](#embedding)
* [What is referencing?](#referencing)
* [What are the advantages of embedding and referencing?](#Embedding_Referencing_Advantages)
* [How do you handle many-to-many relationships?](#many_to_many)
* [How do you handle one-to-many relationships?](#one-to-many)
* [What are schema design patterns?](#schema_design)
* When should you use embedded and references documents?



---

<hr style="border: 2px solid green;">

<h2 id="MongoDB" style="color:green; text-align:center;">What is MongoDB?</h2>


* 📦 **NoSQL Database**
* 📄 Stores data as **JSON-like documents (BSON)**
* 📂 Data organized into **Collections**
* 🧾 Each record is a **Document**
* 🧱 **Schema-flexible** (structure can change)
* ⚡ Designed for **high performance**
* 📈 Supports **horizontal scaling**
* 🌐 Commonly used in **modern web applications**


<hr style="border: 2px solid green;">

<h2 id="MongoDB_relational_databases" style="color:green; text-align:center;">What is the difference between MongoDB and relational databases?</h2>

**MongoDB**

* 📦 **NoSQL Database**
* 📄 Stores data as **Documents (JSON/BSON)**
* 📂 Uses **Collections**
* 🔄 **Flexible Schema**
* ⚡ Better for **unstructured / semi-structured data**
* 📈 Supports **Horizontal Scaling (Sharding)**

**Relational Databases**

* 🗄️ **SQL Database**
* 📊 Stores data in **Tables**
* 🧾 Uses **Rows and Columns**
* 🧱 **Fixed Schema**
* 🔗 Uses **Relationships (Foreign Keys, Joins)**
* 🖥️ Usually **Vertical Scaling**

**Example**

* 📦 **MongoDB:** `Collection → Document`
* 🗄️ **Relational DB:** `Table → Row`


<hr style="border: 2px solid green;">

<h2 id="BSON" style="color:green; text-align:center;">What is BSON?</h2>

* 📄 **BSON = Binary JSON**
* ⚙️ **Binary-encoded format** used by **MongoDB**
* 📦 Used to **store documents internally**
* 🚀 **Faster to parse** than JSON
* 🧩 Supports **additional data types** (Date, ObjectId, Binary, etc.)
* 🔢 More **efficient for storage and traversal**
* 🔄 **JSON-like structure** but stored in **binary format**



<hr style="border: 2px solid green;">

<h2 id="document_in_MongoDB" style="color:green; text-align:center;">What is a document in MongoDB?</h2>


* 📄 **Basic unit of data** in MongoDB
* 🧾 Stored in **BSON (JSON-like format)**
* 📂 Stored inside a **Collection**
* 🔑 Contains **key–value pairs (fields and values)**
* 🆔 Each document has a **unique `_id` field**
* 🔄 **Flexible structure** (fields can vary between documents)

**Example**

```json
{
  "_id": 1,
  "name": "John",
  "age": 25,
  "city": "London"
}
```


<hr style="border: 2px solid green;">

<h2 id="collection" style="color:green; text-align:center;">What is a collection?</h2>


* 📂 **Collection = Group of Documents**
* 📦 Similar to a **Table in relational databases**
* 📄 Stores **multiple documents**
* 🔄 **Schema-less** (documents can have different fields)
* 🗂️ Used to **organize related data**
* ⚡ Created **automatically when first document is inserted**

**Example**

```
users  → Collection

{ name: "John", age: 25 }
{ name: "Sara", age: 30 }
{ name: "Mike", city: "NY" }
```


<hr style="border: 2px solid green;">

<h2 id="_id_field" style="color:green; text-align:center;">What is the `_id` field?</h2>


* 🆔 **Primary unique identifier** for a document
* 📄 **Automatically created** by MongoDB if not provided
* 🔑 Ensures **each document is unique** in a collection
* 🧾 Stored in **every document**
* ⚙️ Default type is **ObjectId**
* 🚀 **Indexed automatically** for fast lookup

**Example**

```json
{
  "_id": ObjectId("65a1b2c3d4e5f67890123456"),
  "name": "John",
  "age": 25
}
```

<hr style="border: 2px solid green;">

<h2 id="MongoDB_architecture" style="color:green; text-align:center;">What are the main components of MongoDB architecture?</h2>


* 🖥️ **mongod** → Main **MongoDB database server**
* 💻 **mongosh / mongo shell** → **Command-line client** to interact with MongoDB
* 📂 **Database** → Container for **collections**
* 📦 **Collection** → Group of **documents**
* 📄 **Document** → **JSON/BSON data record**
* 🆔 **_id Field** → **Unique identifier** for each document
* 🔀 **Sharding** → **Horizontal scaling** by distributing data
* 🔁 **Replication** → Copies the same data to **multiple MongoDB servers** to ensure **backup and high availability**.



<hr style="border: 2px solid green;">

<h2 id="create_list_drop" style="color:green; text-align:center;">How do you create, list and drop a collection?</h2>


**Create Collection**

* 📂 `db.createCollection("users")` → **Creates a new collection**

**List Collections**

* 📋 `show collections` → **Lists all collections in the database**

**Drop Collection**

* 🗑️ `db.users.drop()` → **Deletes the collection**


<hr style="border: 2px solid green;">

<h2 id="capped_collection" style="color:green; text-align:center;">What is a capped collection?</h2>


* 📦 **Fixed-size collection** (storage size is predefined)
* 🔄 **Automatically replaces oldest documents** when limit is reached
* 📥 **Maintains insertion order** (first-in, first-out)
* ✏️ **Individual documents cannot be deleted**
* ⚡ **High write performance**
* 📊 Commonly used for **logs, caching, and real-time data streams**


<hr style="border: 2px solid green;">

<h2 id="capped_normal" style="color:green; text-align:center;">What are the differences between capped and normal collections?</h2>


**Capped Collection**

* 📦 **Fixed-size collection** (size is set when created)
* 🔄 **Old documents automatically replaced** when limit is reached
* 📥 **Insertion order always maintained**
* ✏️ **Cannot delete individual documents**
* ⚡ **Better performance for continuous data writes**
* 📊 Commonly used for **logs, caching, streaming data**

**Normal Collection**

* 📂 **No size limit** (can grow as needed)
* ➕ **Documents keep increasing**
* 🔀 **No guaranteed insertion order**
* ❌ **Documents can be inserted, updated, and deleted**
* 🧩 Used for **general application data storage**


<hr style="border: 2px solid green;">

<h2 id="rename_collection" style="color:green; text-align:center;">How do you rename a collection?</h2>


* ✏️ `db.oldCollectionName.renameCollection("newCollectionName")` → **Renames a collection**
* 🔄 Changes **collection name without losing data**
* 📂 Works **within the same database**

<hr style="border: 2px solid green;">

<h2 id="collection_statistics" style="color:green; text-align:center;">How do you check collection statistics?</h2>


* 📊 `db.collectionName.stats()` → **Shows collection statistics**
* 📄 Displays **document count**
* 💾 Shows **collection storage size**
* 📦 Shows **total data size**
* 📑 Shows **index information**


<hr style="border: 2px solid green;">

<h2 id="validate_collection" style="color:green; text-align:center;">How do you validate a collection?</h2>


* ✔️ `db.collectionName.validate()` → **Validates the collection**
* 🔍 Checks **data and index consistency**
* 🛠️ Helps **detect corrupted documents**
* 📊 Returns **validation report** about the collection


<hr style="border: 2px solid green;">

<h2 id="collection_exists" style="color:green; text-align:center;">How do you check if a collection exists?</h2>

* 📋 `show collections` → **Lists all collections in the current database**
* 🔍 Check if **collection name appears in the list**
* 💻 Run inside **MongoDB shell (mongosh)**


<hr style="border: 2px solid green;">

<h2 id="insert_document" style="color:green; text-align:center;">How do you insert a document?</h2>


* ➕ `db.collectionName.insertOne({...})` → **Inserts a single document**
* 📦 `db.collectionName.insertMany([{...}, {...}])` → **Inserts multiple documents**
* 📄 Document stored as **BSON (JSON-like format)**
* 🆔 MongoDB **automatically adds `_id`** if not provided



<hr style="border: 2px solid green;">

<h2 id="find_documents" style="color:green; text-align:center;">How do you find documents in a collection?</h2>

- 🔍 `db.collectionName.find()` → **Retrieves all documents**
- 🎯 `db.collectionName.find({ field: value })` → **Finds documents matching a condition**
- 📄 Returns **documents in JSON/BSON format**
- ⚡ Used to **query data from a collection**


<hr style="border: 2px solid green;">

<h2 id="find_single_document" style="color:green; text-align:center;">How do you find a single document?</h2>


* 🔍 `db.collectionName.findOne()` → **Returns one document**
* 🎯 `db.collectionName.findOne({ field: value })` → **Finds one document matching a condition**
* 📄 Returns the **first matching document**
* ⚡ Used when **only one record is needed**



<hr style="border: 2px solid green;">

<h2 id="update_document" style="color:green; text-align:center;">How do you update a document?</h2>

* ✏️ `db.collectionName.updateOne({filter}, {$set: {field: value}})` → **Updates one document**
* 🔄 `db.collectionName.updateMany({filter}, {$set: {field: value}})` → **Updates multiple documents**
* 🎯 **Filter** → Selects which document to update
* 🧩 `$set` → **Updates specific fields in a document**



<hr style="border: 2px solid green;">

<h2 id="replace_document" style="color:green; text-align:center;">How do you replace a document?</h2>


* 🔄 `db.collectionName.replaceOne({filter}, {newDocument})` → **Replaces an entire document**
* 🎯 **Filter** → Selects which document to replace
* 📄 **Old document is completely replaced**
* 🧩 **New document structure is used**
* 🆔 `_id` field **remains unchanged**


<hr style="border: 2px solid green;">

<h2 id="delete_document" style="color:green; text-align:center;">How do you delete a document?</h2>


* 🗑️ `db.collectionName.deleteOne({filter})` → **Deletes one document**
* 🗑️ `db.collectionName.deleteMany({filter})` → **Deletes multiple documents**
* 🎯 **Filter** → Selects which document(s) to delete
* ⚡ Used to **remove data from a collection**


<hr style="border: 2px solid green;">

<h2 id="update_replace" style="color:green; text-align:center;">What is the difference between update and replace?</h2>


**Update**

* ✏️ **Modifies specific fields**
* 🧩 Uses **update operators** like `$set`
* 📄 **Other fields remain unchanged**
* ⚡ Used for **partial document changes**

**Replace**

* 🔄 **Replaces the entire document**
* 📄 **Old document removed**
* 🧩 **New document structure inserted**
* 🆔 `_id` **remains the same**



<hr style="border: 2px solid green;">

<h2 id="filter_documents_using_conditions" style="color:green; text-align:center;">How do you filter documents using conditions?</h2>

* 🔍 `db.collectionName.find({ field: value })` → **Filters documents by condition**
* 🎯 `{ field: value }` → **Matches specific field values**
* 📄 Returns **only documents that satisfy the condition**
* ⚡ Used to **query specific data from a collection**

**Example**

```
db.users.find({ age: 25 })
```


<hr style="border: 2px solid green;">

<h2 id="comparison_operators" style="color:green; text-align:center;">How do you use comparison operators?</h2>

* ⚖️ **`$eq` → Equal to**

  ```javascript
  db.users.find({ age: { $eq: 25 } })
  ```

* 🔼 **`$gt` → Greater than**

  ```javascript
  db.users.find({ age: { $gt: 25 } })
  ```

* 🔽 **`$lt` → Less than**

  ```javascript
  db.users.find({ age: { $lt: 25 } })
  ```

* 🔼➖ **`$gte` → Greater than or equal**

  ```javascript
  db.users.find({ age: { $gte: 25 } })
  ```

* 🔽➖ **`$lte` → Less than or equal**

  ```javascript
  db.users.find({ age: { $lte: 25 } })
  ```

* ❌ **`$ne` → Not equal**

  ```javascript
  db.users.find({ age: { $ne: 25 } })
  ```


<hr style="border: 2px solid green;">

<h2 id="logical_operators" style="color:green; text-align:center;">How do you use logical operators?</h2>


* 🔗 **`$and` → Matches all conditions**

```javascript
db.users.find({
  $and: [
    { age: { $gt: 25 } },
    { city: "London" }
  ]
})
```

* 🔀 **`$or` → Matches any condition**

```javascript
db.users.find({
  $or: [
    { age: 25 },
    { city: "Paris" }
  ]
})
```

* ❌ **`$not` → Negates a condition**

```javascript
db.users.find({
  age: { $not: { $gt: 25 } }
})
```

* 🚫 **`$nor` → Matches documents that fail all conditions**

```javascript
db.users.find({
  $nor: [
    { age: 25 },
    { city: "London" }
  ]
})
```


<hr style="border: 2px solid green;">

<h2 id="query_nested_documents?" style="color:green; text-align:center;">How do you query nested documents?</h2>


👤 **User:** This returns user details based on address having London location users list, right?

🤖 **Answer:**

* ✔️ **Yes**
* 🔍 Query checks **nested field value**
* 📍 Finds users where **`address.city = "London"`**
* 📄 Returns **all matching user documents**

**Example**

```javascript
db.users.find({ "address.city": "London" })
```

* 👥 Returns **all users whose city inside address is London**


<hr style="border: 2px solid green;">

<h2 id="query_array_elements" style="color:green; text-align:center;">How do you query array elements?</h2>


* 📄 Use **field name** to match array elements
* 🔍 `db.collectionName.find({ arrayField: value })` → **Finds documents containing that value in the array**

**Example 1 – Match exact element**

```javascript id="g4h9zx"
db.users.find({ hobbies: "reading" })
```

* 📚 Finds users whose **hobbies array contains "reading"**

**Example 2 – Match element with condition**

```javascript id="k8v2la"
db.users.find({ "scores": { $gt: 80 } })
```

* 🎯 Finds users with **any score greater than 80 in the scores array**

**Example 3 – Match specific position**

```javascript id="v2z7pk"
db.users.find({ "hobbies.0": "reading" })
```

* 📍 Finds users whose **first hobby is "reading"**


<hr style="border: 2px solid green;">

<h2 id="sort_query_results" style="color:green; text-align:center;">How do you sort query results?</h2>


* 🔝 Use **`sort()`** to order results
* 📄 Syntax: `db.collectionName.find().sort({ field: 1 or -1 })`

  * `1` → **Ascending order**
  * `-1` → **Descending order**

**Example 1 – Ascending**

```javascript id="a1b2c3"
db.users.find().sort({ age: 1 })
```

* 🔼 Returns users **sorted by age from lowest to highest**

**Example 2 – Descending**

```javascript id="d4e5f6"
db.users.find().sort({ age: -1 })
```

* 🔽 Returns users **sorted by age from highest to lowest**

<hr style="border: 2px solid green;">

<h2 id="limit_query_results" style="color:green; text-align:center;">How do you limit query results?</h2>

* 🔢 Use **`limit()`** to restrict the number of documents returned
* 📄 Syntax: `db.collectionName.find().limit(n)`

  * `n` → **Number of documents to return**

**Example**

```javascript id="p9q8r7"
db.users.find().limit(5)
```

* 📝 Returns **only the first 5 documents** from the query results


<hr style="border: 2px solid green;">

<h2 id="skip_documents" style="color:green; text-align:center;">How do you skip documents?</h2>


* ⏭️ Use **`skip()`** to ignore a number of documents in the result
* 📄 Syntax: `db.collectionName.find().skip(n)`

  * `n` → **Number of documents to skip**

**Example**

```javascript id="s3t4u5"
db.users.find().skip(5)
```

* 📝 Skips the **first 5 documents** and returns the rest

* 🔀 Often used with **`limit()`** for pagination

```javascript id="v6w7x8"
db.users.find().skip(5).limit(5)
```

* 📄 Returns **documents 6 to 10**



<hr style="border: 2px solid green;">

<h2 id="count_documents" style="color:green; text-align:center;"> How do you count documents?</h2>


* 🔢 Use **`countDocuments()`** to get number of documents matching a query
* 📄 Syntax: `db.collectionName.countDocuments({ filter })`

**Example 1 – Count all documents**

```javascript id="c1d2e3"
db.users.countDocuments({})
```

* 📝 Returns **total number of documents** in the collection

**Example 2 – Count with condition**

```javascript id="f4g5h6"
db.users.countDocuments({ age: { $gt: 25 } })
```

* 📝 Returns **number of users with age greater than 25**


<hr style="border: 2px solid green;">

<h2 id="exists" style="color:green; text-align:center;">How do you check if a field exists?</h2>


* ✅ Use **`$exists`** operator
* 📄 Syntax: `db.collectionName.find({ field: { $exists: true/false } })`

**Example 1 – Field exists**

```javascript id="e1f2g3"
db.users.find({ phone: { $exists: true } })
```

* 📞 Returns users who **have the `phone` field**

**Example 2 – Field does not exist**

```javascript id="h4i5j6"
db.users.find({ phone: { $exists: false } })
```

* ❌ Returns users who **do not have the `phone` field**





<hr style="border: 2px solid green;">

<h2 id="aggregation_MongoDB" style="color:green; text-align:center;">What is aggregation in MongoDB?</h2>


* 📊 **Aggregation** = **Combining and calculating data** from multiple documents
* 🔄 Helps to **summarize, group, or transform data**
* 🧮 Can do things like **count, sum, average, min, max**
* 🗂️ Can **group documents by a field** (like city, category)
* ⚡ Used for **reports, stats, and analytics**

**Simple Example – Count users in each city**

```javascript id="agg3"
db.users.aggregate([
  { $group: { _id: "$city", totalUsers: { $sum: 1 } } }
])
```

* 📝 Returns **how many users are in each city**


<hr style="border: 2px solid green;">

<h2 id="aggregation_pipeline" style="color:green; text-align:center;">What is the aggregation pipeline?</h2>



* 🔄 **Aggregation Pipeline** = **Step-by-step data processing** in MongoDB
* 📊 Takes documents from a collection and **passes them through multiple stages**
* 🛠️ Each stage **transforms, filters, or groups** the data
* ⚡ Final result is **computed or summarized data**
* 🧩 Stages are **applied in order**, like a pipeline

**Example – Users count by city, sorted by total**

```javascript id="aggpipe1"
db.users.aggregate([
  { $group: { _id: "$city", totalUsers: { $sum: 1 } } },
  { $sort: { totalUsers: -1 } }
])
```

* 📝 First **groups users by city**, then **sorts cities by total users**

* 💡 Think of it like **a factory assembly line**: data goes through **one stage at a time**, gets processed, and comes out as the final result.


<hr style="border: 2px solid green;">

<h2 id="stage" style="color:green; text-align:center;">What is the `$match`, `$group`, `$project`, `$sort`, `$limit`, `$lookup` and `$unwind` stage?</h2>


**1. `$match`**

* 🔍 **Filters documents** based on a condition
* 📝 Works like a **WHERE clause** in SQL
* **Example:**

```javascript
{ $match: { age: { $gt: 25 } } }
```

**2. `$group`**

* 🧮 **Groups documents by a field** and computes values (sum, avg, etc.)
* 📝 Like **GROUP BY** in SQL
* **Example:**

```javascript
{ $group: { _id: "$city", totalUsers: { $sum: 1 } } }
```

**3. `$project`**

* ✏️ **Selects which fields to include or exclude**
* 📝 Can **create new fields**
* **Example:**

```javascript
{ $project: { name: 1, city: 1, _id: 0 } }
```

**4. `$sort`**

* 🔝 **Sorts documents** by field(s)
* **Example:**

```javascript
{ $sort: { age: -1 } }  // Descending order
```

**5. `$limit`**

* 🔢 **Limits number of documents** returned
* **Example:**

```javascript
{ $limit: 5 }
```

**6. `$lookup`**

* 🔗 **Joins two collections**
* 📝 Like a **LEFT JOIN** in SQL
* **Example:**

```javascript
{
  $lookup: {
    from: "orders",
    localField: "_id",
    foreignField: "userId",
    as: "userOrders"
  }
}
```

**7. `$unwind`**

* 📄 **Deconstructs an array field** into multiple documents
* 📝 Each array element becomes a **separate document**
* **Example:**

```javascript
{ $unwind: "$hobbies" }
```

* ⚡ Using these stages together forms the **aggregation pipeline** for powerful data processing.



<hr style="border: 2px solid green;">

<h2 id="perform_aggregation" style="color:green; text-align:center;">How do you perform aggregation on arrays?</h2>


* 🔄 **Use aggregation pipeline stages with array operators**
* 🔧 `$unwind` → **Breaks array into multiple documents**
* 🧮 `$group` → **Perform calculations on array elements**
* 📄 `$project` → **Select or transform array fields**

**Example – Count how many hobbies each user has**

```javascript id="aggarray1"
db.users.aggregate([
  { $unwind: "$hobbies" },
  { $group: { _id: "$name", totalHobbies: { $sum: 1 } } }
])
```

* 🔹 `$unwind` → Creates **one document per hobby**
* 🔹 `$group` → Counts **total hobbies per user**

**Example – Filter array elements**

```javascript id="aggarray2"
db.users.aggregate([
  { $project: { name: 1, hobbies: { $filter: { input: "$hobbies", as: "h", cond: { $eq: ["$$h", "reading"] } } } } }
])
```

* 🔹 `$filter` → **Keeps only "reading" in hobbies array**

* ⚡ Aggregation lets you **analyze and transform arrays** like normal fields
  
  

<hr style="border: 2px solid green;">

<h2 id="index_MongoDB" style="color:green; text-align:center;">What is an index in MongoDB?</h2>


* 🏷️ **Index** → Special data structure to **improve query speed**
* 🔍 Works like a **book index** to find data quickly
* ⚡ **Speeds up read operations** (find, sort, filter)
* 📝 Can be created on **one or more fields**
* 🧩 Helps **avoid scanning the whole collection**

**Example – Create index on `name` field**

```javascript id="idx1"
db.users.createIndex({ name: 1 })  // 1 = ascending
```

* 🔝 Queries using `name` will be **much faster**



<hr style="border: 2px solid green;">

<h2 id="why_indexes" style="color:green; text-align:center;">Why are indexes used?</h2>

* 🔍 **Speed up queries** → Find documents faster without scanning the whole collection
* 🔀 **Improve sorting performance** → Makes `sort()` faster
* 🎯 **Efficient filtering** → Queries with conditions (`$eq`, `$gt`, etc.) run quicker
* 🧩 **Support unique constraints** → Ensure field values are unique (`unique index`)
* ⚡ **Reduce server load** → Less CPU and I/O used during queries

**Example**

```javascript id="idx3"
db.users.createIndex({ email: 1 }, { unique: true })
```

* ✅ Ensures **no duplicate emails** and **faster search by email**



<hr style="border: 2px solid green;">

<h2 id="compound_index" style="color:green; text-align:center;">How do you create an index and compound index?</h2>

**1️⃣ Single-field Index**

* 📄 Index on **one field**
* **Syntax:**

```javascript id="idx4"
db.users.createIndex({ name: 1 })  // ascending index on name
```

**2️⃣ Compound Index**

* 📦 Index on **multiple fields**
* ⚡ Speeds up queries **filtering/sorting on multiple fields**
* **Syntax:**

```javascript id="idx5"
db.users.createIndex({ name: 1, age: -1 })  // name ascending, age descending
```

* 📝 **Rule:** Order of fields in compound index matters for query performance
* 🔍 Used for **queries that filter or sort by multiple fields**



<hr style="border: 2px solid green;">

<h2 id="view_indexes" style="color:green; text-align:center;">How do you view indexes in a collection?</h2>


* 📋 **List all indexes** in a collection
* **Syntax:**

```javascript id="idx6"
db.collectionName.getIndexes()
```

**Example**

```javascript id="idx7"
db.users.getIndexes()
```

* 📝 Shows:

  * **Index name**
  * **Fields indexed**
  * **Type of index** (ascending/descending, unique, etc.)
* 🔍 Useful to **check existing indexes and optimize queries**


<hr style="border: 2px solid green;">

<h2 id="AAAAAAAAAAAAAAAAAA" style="color:green; text-align:center;">How do you drop an index?</h2>


* 🗑️ **Remove an index** from a collection
* **Syntax by index name:**

```javascript id="idx8"
db.collectionName.dropIndex("indexName")
```

* **Syntax by fields:**

```javascript id="idx9"
db.collectionName.dropIndex({ name: 1 })
```

**Example**

```javascript id="idx10"
db.users.dropIndex({ email: 1 })  // Drops index on email field
```

* ⚡ Helps to **remove unused or unnecessary indexes** to save storage and improve write performance



<hr style="border: 2px solid green;">

<h2 id="drop_index" style="color:green; text-align:center;">How do you drop an index?</h2>


* 🗑️ **Remove an index** from a collection
* **Syntax by index name:**

```javascript id="idx8"
db.collectionName.dropIndex("indexName")
```

* **Syntax by fields:**

```javascript id="idx9"
db.collectionName.dropIndex({ name: 1 })
```

**Example**

```javascript id="idx10"
db.users.dropIndex({ email: 1 })  // Drops index on email field
```

* ⚡ Helps to **remove unused or unnecessary indexes** to save storage and improve write performance




<hr style="border: 2px solid green;">

<h2 id="types_indexes" style="color:green; text-align:center;">What is a unique, text, sparse and TTL index?</h2>

**1️⃣ Unique Index**

* 🔑 Ensures **field values are unique** in the collection
* ⚡ Prevents **duplicate entries**
* **Example:**

```javascript id="ui1"
db.users.createIndex({ email: 1 }, { unique: true })
```

**2️⃣ Text Index**

* 📄 Supports **text search** in string fields
* 🔍 Allows queries like `$text` for **keyword search**
* **Example:**

```javascript id="ti1"
db.users.createIndex({ name: "text" })
```

**3️⃣ Sparse Index**

* 🌱 Indexes **only documents where the field exists**
* ❌ Ignores documents **missing the field**
* **Example:**

```javascript id="si1"
db.users.createIndex({ phone: 1 }, { sparse: true })
```

**4️⃣ TTL (Time-To-Live) Index**

* ⏳ Automatically **deletes documents after a specified time**
* 🕒 Useful for **temporary data, logs, or sessions**
* **Example:**

```javascript id="ttl1"
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 })
```

* ⚡ These indexes **enhance performance** and **enforce rules** depending on your data needs




<hr style="border: 2px solid green;">

<h2 id="modeling" style="color:green; text-align:center;">What is data modeling in MongoDB?</h2>


* 🧩 **Data Modeling** → Designing how **data is organized and stored** in MongoDB
* 📄 Decides **how documents, collections, and relationships** are structured
* 🔄 Helps in **efficient querying, scalability, and performance**
* ⚡ Takes advantage of **MongoDB’s flexible schema**

**Example – Two ways to store user orders**

**1️⃣ Embedding (nested documents)**

```javascript id="dm1"
{
  _id: 1,
  name: "John",
  orders: [
    { orderId: 101, product: "Book" },
    { orderId: 102, product: "Pen" }
  ]
}
```

**2️⃣ Referencing (separate collections)**

```javascript id="dm2"
// Users collection
{ _id: 1, name: "John" }

// Orders collection
{ orderId: 101, userId: 1, product: "Book" }
{ orderId: 102, userId: 1, product: "Pen" }
```

* 📝 Choice depends on **query patterns, size, and performance**



<hr style="border: 2px solid green;">

<h2 id="embedding" style="color:green; text-align:center;">What is embedding?</h2>



* 📦 **Embedding** → Storing **related data inside the same document**
* 📄 Uses **nested documents or arrays**
* ⚡ Helps **retrieve related data in a single query**
* 🔄 Reduces need for **joins or `$lookup`**
* 🧩 Best for **data that is frequently accessed together**

**Example**

```javascript
{
  _id: 1,
  name: "John",
  address: {
    city: "London",
    country: "UK"
  }
}
```

* 📍 Here **address is embedded inside the user document**.



<hr style="border: 2px solid green;">

<h2 id="referencing" style="color:green; text-align:center;">What is referencing?</h2>


* 🔗 **Referencing** → Storing **related data in separate documents**
* 🆔 Documents are linked using **ID fields**
* 📂 Data stored in **different collections**
* 🔍 Often combined using **`$lookup`**
* 🧩 Best for **large or frequently changing data**

**Example**

```javascript
// users collection
{ _id: 1, name: "John" }

// orders collection
{ orderId: 101, userId: 1, product: "Book" }
```

* 📍 Here **`userId` references the user document**.



<hr style="border: 2px solid green;">

<h2 id="Embedding_Referencing_Advantages" style="color:green; text-align:center;">What are the advantages of embedding and referencing?</h2>


**Embedding – Advantages**

* ⚡ **Faster reads** (data in one document)
* 📄 **Single query** retrieves related data
* 🔄 **No joins needed** (`$lookup` not required)
* 🧩 Good for **data used together frequently**

**Referencing – Advantages**

* 📂 **Better for large datasets**
* 🔁 **Avoids data duplication**
* ✏️ **Easier to update shared data**
* 🧩 Good for **complex relationships between collections**


<hr style="border: 2px solid green;">

<h2 id="many_to_many" style="color:green; text-align:center;">How do you handle many-to-many relationships?</h2>


* 🔗 Use **referencing between collections**
* 🆔 Store **IDs of related documents**
* 📂 Data kept in **separate collections**
* 🔍 Use **`$lookup`** to combine related data

**Example**

```javascript
// students collection
{ _id: 1, name: "John", courseIds: [101, 102] }

// courses collection
{ _id: 101, title: "Math" }
{ _id: 102, title: "Science" }
```

* 📍 One **student can have many courses**
* 📍 One **course can have many students**


<hr style="border: 2px solid green;">

<h2 id="one-to-many" style="color:green; text-align:center;">How do you handle one-to-many relationships?</h2>

* 📦 Can be handled using **Embedding** or **Referencing**
* 🔗 Depends on **data size and query needs**

**1️⃣ Embedding (Common for small related data)**

* 📄 Store **multiple related items inside one document**
* ⚡ **Fast reads** (single query)

**Example**

```javascript
{
  _id: 1,
  name: "John",
  orders: [
    { orderId: 101, product: "Book" },
    { orderId: 102, product: "Pen" }
  ]
}
```

* 📍 **One user → many orders**

**2️⃣ Referencing (Better for large data)**

* 📂 Store data in **separate collections**
* 🆔 Use **reference ID**

```javascript
// users
{ _id: 1, name: "John" }

// orders
{ orderId: 101, userId: 1, product: "Book" }
{ orderId: 102, userId: 1, product: "Pen" }
```

* 📍 **Orders reference the user using `userId`**



<hr style="border: 2px solid green;">

<h2 id="schema_design" style="color:green; text-align:center;">What are schema design patterns?</h2>


* 🧩 **Schema Design Patterns** → Common **data modeling strategies** used in MongoDB
* 📄 Help to **structure documents and collections efficiently**
* ⚡ Improve **query performance and scalability**
* 🔄 Solve **common data modeling problems**

**Common Patterns**

* 📦 **Embedding Pattern** → Store related data in the **same document**

* 🔗 **Reference Pattern** → Store related data in **separate collections using IDs**

* 📚 **Bucket Pattern** → Group related records into **a single document (time-series data)**

* 🪟 **Subset Pattern** → Store **frequently used data separately for faster access**

* 📊 **Computed Pattern** → Store **pre-calculated values** to reduce repeated calculations

* 📝 These patterns help design **efficient MongoDB schemas for real-world applications**.

