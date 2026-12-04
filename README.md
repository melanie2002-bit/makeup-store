
# 💄 Makeup Store Management 🛍️

![Banner](banner.png)

[![Python](https://img.shields.io/badge/Python-3.13-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen)]()
[![Tests](https://img.shields.io/badge/Tests-4%20Passed-success.svg)]()

---

## 📖 Overview

**Makeup Store Management** is a beginner-friendly **Python CLI project** to manage a cosmetic shop.
It lets you **add, search, edit, and delete products**.
All data is stored persistently in a simple text-based database: **`record.txt`**.

Melanie Brown's description - This application currently manages a makeup shop. In the application, you are able to search for, add, edit, and delete products. You are also able to view all products only by their names, or you can view all products including their details. Input data gets stored in a text file named record.txt. 

---

## ✨ Features

| Feature               | Description                               |
| --------------------- | ----------------------------------------- |
| ➕ Add Product         | Add new items to the product list         |
| 🔍 Search             | Find products quickly                     |
| 📝 Edit               | Update existing product details           |
| ❌ Delete              | Remove products from database             |
| 📋 View All Names     | List only product names                   |
| 📦 View All Products  | Show full product details with formatting |
| 🚪 Exit Program       | Gracefully exit the application           |
| 💾 Persistent Storage | Data saved in `record.txt` (with backup)  |

---

## Melanie Brown's Improvements

Feature 1: I updated app.py so the search, editing, and deletion functions work reliably and match what README.md specifies. Users can now look up records accurately and modify or remove store inventory when needed.

Feature 2: I added a color category to app.py so each product can be more specific. This lets the store keep multiple color variations of the same product without confusion.

Feature 3: I added a stock function in app.py to show how many items of a certain product remain available. You can also edit this stock for each product whenever you'd like. Choosing the list stock option in the menu shows the stock of every item in the store. 

## Melanie Brown's Tests/Limitations

To test my program, I made sure to add at least 4 products to the store. I tested searching for each product by both the product name and the company names. I tested editing each product as well, whether it was the color, the stock, the name, etc. I also made sure I could delete any product, and I verified the deletion by checking record.txt. After adding several products, I tested my stock function and made sure that all products and the correct stock came up. 

I initially wanted to have some sort of counter to automatically count/edit stock. However, I figured I'd have to add another feature like a user buying a product and incorporate that into app.py. Because that would be outside of the scope of my feature implementation idea, I figured I could just make it so the store manager (the person running the program) can manually edit stock. 

## Melanie Brown's Description of AI Use

For my first feature, I mainly copied the formatting of the other working functions based on the main() function. I wanted it to be simple, so I fixed the main function first by adding obj.____() to each one. I then went and used a combination of Copilot and Gemini to give me guidance and suggestions on the best way to fix the search function. Once I got enough guidance, I applied similar logic to the other two broken functions. I didn't use any AI assistance on my second feature. On my third feature, I used some AI assistance for my list_product_stock function. Copilot actually suggested I use that function to list all products and their stock instead of doing a search for the product and then listing. Copilot also helped me with some of my syntax and suggested some code that we haven't gone over in class yet. 

## 📂 Project Structure

```
makeup-store/
│── app.py                  # Main program
│── record backup.txt        # Backup (ignored in git)
│── record.txt               # Temporary records (ignored in git)
│── sample.txt               # Example product data
│── banner.png               # Project banner
│── LICENSE                  # License file
│── README.md                # Project documentation
│── tests/
│    └── test_makeupworld.py # Unit tests
│── .gitignore               # Ignore unwanted files
```

---

## 🚀 Installation & Usage

1. Clone the repository:

   ```bash
   git clone https://github.com/Rumaisas-islam/makeup-store.git
   cd makeup-store
   ```

2. Run the program:

   ```bash
   python app.py
   ```

---

## 🧪 Running Tests

This project uses **pytest** for testing.

Run all tests:

```bash
pytest
```

Expected output: ✅ All tests should pass.

---

## 📜 License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

## 🙌 Author

👩‍💻 Developed with ❤️ by **[Rumaisas-islam](https://github.com/Rumaisas-islam)**