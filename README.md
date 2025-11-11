# vibe-matcher
Vibe Matcher – Mini Recommender We match a user’s vibe query (e.g., “energetic urban chic”) to fashion products by embedding product text and the query, then ranking by cosine similarity. Why AI at Nexora? Because AI lets us turn fuzzy intent (“vibes”) into concrete picks, improving discovery, conversion, and delight with tiny, fast models .
# Vibe Matcher – Fashion Recommendation System

Vibe Matcher recommends fashion items based on the *vibe* or mood the user describes (for example: “energetic urban chic” or “cozy stay-at-home”). Instead of matching exact keywords, it uses vector embeddings and cosine similarity to understand the *style feeling* behind the text, making recommendations more personal and intuitive.

---

## 🔍 How It Works
1. We create a small dataset of fashion products with names and descriptions.
2. Product descriptions are converted into vector embeddings.
3. The user types a vibe or mood input.
4. The input is also converted into an embedding.
5. Using **cosine similarity**, the system finds and returns the **top matching products**.

If OpenAI embeddings are not available, the notebook automatically falls back to **TF-IDF**, so the system still works.


## 📓 Notebook Link (Open in Google Colab)
> Replace this with your actual link:  
https://colab.research.google.com/your-notebook-link-here


## 🚀 Running the Notebook
### In Google Colab:
1. Open the notebook.
2. Go to **View → Variables → + Add Variable**
3. Add:
    ```
    Name: OPENAI_API_KEY
    Value: <your API key>
    ```
4. Run all cells.

No API key? → The notebook will **automatically fall back to TF-IDF mode**.

---

## 🧪 Example Vibe Inputs
Try these in the notebook:
