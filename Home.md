## MongoDB — Working with Lists (Arrays) of Objects

### 1. Find documents where a list contains a specific value
```javascript
// Finds all documents where the 'tags' array contains the value "blue"
db.collection.find({
  tags: "blue"
})
```

### 2. Find documents where a list contains an object with a specific field
```javascript
// Finds documents where any object in 'items' has a field 'type' equal to "book"
db.collection.find({
  "items.type": "book"
})
```

### 3. Match multiple fields in the same object inside the list
```javascript
// Matches documents where a single object in 'items' has BOTH type = "book" AND title = "MongoDB Guide"
db.collection.find({
  items: {
    $elemMatch: {
      type: "book",
      title: "MongoDB Guide"
    }
  }
})
```

### 4. Match a field in the list object using regex
```javascript
// Finds documents where any object in 'items' has 'title' containing "mongo" (case-insensitive)
db.collection.find({
  "items.title": { $regex: "mongo", $options: "i" }
})
```

### 5. Match multiple conditions in the same object with regex
```javascript
// Matches documents where the same object in 'items' has type = "book" AND title containing "mongo"
db.collection.find({
  items: {
    $elemMatch: {
      type: "book",
      title: { $regex: "mongo", $options: "i" }
    }
  }
})
```

### 6. Count elements in a list for each document
```javascript
// Projects a new field 'itemsCount' that contains the number of elements in the 'items' array
db.collection.aggregate([
  {
    $project: {
      name: 1,
      itemsCount: { $size: "$items" }
    }
  }
])
```

### 7. Find documents with a list of a specific size
```javascript
// Finds documents where the 'items' array has exactly 2 elements
db.collection.find({
  items: { $size: 2 }
})
```

### 8. Count total elements across the entire collection
```javascript
// Calculates the total number of array elements in 'items' for all documents
db.collection.aggregate([
  { $project: { itemsCount: { $size: "$items" } } },
  { $group: { _id: null, totalItems: { $sum: "$itemsCount" } } }
])
```

### 9. Count only matching elements in the list (regex + filter)
```javascript
// Counts only the elements in 'items' where type = "book" AND title matches /mongo/i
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
