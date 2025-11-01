# E-commerce Catalog with Nested Document Structure in MongoDB

## Objective
Design and implement an e-commerce catalog using MongoDB where each product contains nested variants. This showcases MongoDB’s flexible document model, effective schema design, and querying/manipulating nested documents within a single collection.

## Sample Mongoose Schema for Product
```js
const mongoose = require('mongoose');

const VariantSchema = new mongoose.Schema({
  color: { type: String, required: true },
  size: { type: String, required: true },
  stock: { type: Number, required: true, min: 0 }
}, { _id: false });

const ProductSchema = new mongoose.Schema({
  name: { type: String, required: true, trim: true },
  price: { type: Number, required: true, min: 0 },
  category: { type: String, required: true, index: true },
  variants: { type: [VariantSchema], default: [] },
}, { timestamps: true });

module.exports = mongoose.model('Product', ProductSchema);
```

## Example Product Documents (with multiple variants)
```json
[
  {
    "name": "Classic T-Shirt",
    "price": 19.99,
    "category": "Apparel",
    "variants": [
      { "color": "Black", "size": "S", "stock": 25 },
      { "color": "Black", "size": "M", "stock": 40 },
      { "color": "White", "size": "L", "stock": 10 }
    ]
  },
  {
    "name": "Sneakers 2.0",
    "price": 79.5,
    "category": "Footwear",
    "variants": [
      { "color": "Red", "size": "8", "stock": 5 },
      { "color": "Red", "size": "9", "stock": 0 },
      { "color": "Blue", "size": "10", "stock": 7 }
    ]
  },
  {
    "name": "Wireless Headphones",
    "price": 129.0,
    "category": "Electronics",
    "variants": [
      { "color": "Black", "size": "Standard", "stock": 15 },
      { "color": "Silver", "size": "Standard", "stock": 3 }
    ]
  }
]
```

## MongoDB Shell Queries and Equivalent Mongoose Methods

- Retrieve all products
  - Mongo Shell:
    ```js
    db.products.find({});
    ```
  - Mongoose:
    ```js
    Product.find({});
    ```

- Filter products by category (e.g., "Apparel")
  - Mongo Shell:
    ```js
    db.products.find({ category: "Apparel" });
    ```
  - Mongoose:
    ```js
    Product.find({ category: "Apparel" });
    ```

- Project specific variant details (only name and variants.color/size, hide _id)
  - Mongo Shell (project only needed fields):
    ```js
    db.products.find({}, { _id: 0, name: 1, "variants.color": 1, "variants.size": 1 });
    ```
  - Mongoose:
    ```js
    Product.find({}, { _id: 0, name: 1, "variants.color": 1, "variants.size": 1 });
    ```

- Find products where a specific variant attribute matches (e.g., any variant with color "Black")
  - Mongo Shell:
    ```js
    db.products.find({ "variants.color": "Black" });
    ```
  - Mongoose:
    ```js
    Product.find({ "variants.color": "Black" });
    ```

- Update a nested variant stock (e.g., set stock=0 for Black/M size of Classic T-Shirt)
  - Mongo Shell (positional operator):
    ```js
    db.products.updateOne(
      { name: "Classic T-Shirt", "variants.color": "Black", "variants.size": "M" },
      { $set: { "variants.$.stock": 0 } }
    );
    ```
  - Mongoose:
    ```js
    await Product.updateOne(
      { name: "Classic T-Shirt", "variants.color": "Black", "variants.size": "M" },
      { $set: { "variants.$.stock": 0 } }
    );
    ```

## Quick Start (Mongo Shell)
```js
// 1) Create collection (optional)
db.createCollection('products');

// 2) Insert sample docs
const docs = [ /* use the JSON array above */ ];
db.products.insertMany(docs);

// 3) Run queries
printjson(db.products.find({}).toArray());
printjson(db.products.find({ category: 'Apparel' }).toArray());
printjson(db.products.find({}, { _id: 0, name: 1, "variants.color": 1, "variants.size": 1 }).toArray());
```

## Notes
- Variants are embedded because they are tightly coupled to the product and are read together frequently.
- Use indexes on category and any frequently filtered nested fields as needed (e.g., variants.color via a multikey index).
- The examples mirror the assignment expectations and demonstrate nested document access and manipulation.
