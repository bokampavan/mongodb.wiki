## MongoDB — Working with Lists (Arrays) of Objects

---

### 🔍 Basic Array Value Queries

```javascript
// 1. Find documents where a list contains a specific value
// Example: Find docs where 'tags' contains "blue"
db.collection.find({
  tags: "blue"
})

// 2. Find documents where a list contains an object with a specific field
// Example: Any object in 'items' has a field 'type' equal to "book"
db.collection.find({
  "items.type": "book"
})
```

---

### 🎯 Matching Multiple Conditions in the Same Array Element

```javascript
// 3. Match multiple fields in the same object inside the list
// Example: One object in 'items' must have BOTH type = "book" AND title = "MongoDB Guide"
db.collection.find({
  items: {
    $elemMatch: {
      type: "book",
      title: "MongoDB Guide"
    }
  }
})

// 4. Match a field in the list object using regex
// Example: 'title' contains "mongo" (case-insensitive) in any 'items' object
db.collection.find({
  "items.title": { $regex: "mongo", $options: "i" }
})

// 5. Match multiple conditions in the same object with regex
// Example: type = "book" AND title contains "mongo"
db.collection.find({
  items: {
    $elemMatch: {
      type: "book",
      title: { $regex: "mongo", $options: "i" }
    }
  }
})
```

---

### 📊 Counting Elements in Arrays

```javascript
// 6. Count elements in a list for each document
// Creates a new field 'itemsCount' with the number of elements in 'items'
db.collection.aggregate([
  {
    $project: {
      name: 1,
      itemsCount: { $size: "$items" }
    }
  }
])

// 7. Find documents with a list of a specific size
// Example: 'items' array must have exactly 2 elements
db.collection.find({
  items: { $size: 2 }
})

// 8. Count total elements across the entire collection
// Sum of lengths of all 'items' arrays in all documents
db.collection.aggregate([
  { $project: { itemsCount: { $size: "$items" } } },
  { $group: { _id: null, totalItems: { $sum: "$itemsCount" } } }
])
```

---

### 🎯 Counting Only Matching Elements in Arrays

```javascript
// 9. Count only matching elements in the list (regex + filter)
// Example: Count how many 'items' have type = "book" AND title matches /mongo/i
db.collection.aggregate([
  {
    $project: {
      name: 1,
      matchingCount: {
        $size: {
          $filter: {
            input: "$items",
            as: "item",
            cond: {
              $and: [
                { $eq: ["$$item.type", "book"] },
                { $regexMatch: { input: "$$item.title", regex: "mongo", options: "i" } }
              ]
            }
          }
        }
      }
    }
  }
])
```
