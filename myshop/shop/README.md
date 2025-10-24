Category models.
name = giving each category a name.
slug = for creating a name with unique URL.

Product models.
 * category: A Foreignkey to the Category model. Thi is one-to-many relationship. A product belongs to one category and a category contains multiple products.

 * name: The name of the product.
 * slug: The slug for this product to build beautiful URLs.
 * image: A product image.
 * description: A product's description
 * price: this column is to store the price of a product. it's have a maximum number of 10 digits and decimal places.
 * available: A Boolean value which indicates whether the product is available or not.
 * created_at: The field that stores when the object was created
 * updated: The field stores when the object was last updated.


Prepopulated_fields: In django the prepopulated_fields in django automatically fills in some fields(like slug) based on another field. As the user types the "name", automatically fill the slug with a slugified version. 