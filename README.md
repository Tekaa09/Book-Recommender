# 📚 Book Recommender: Digital Library (Team 7)

A bilingual (Vietnamese / English) library app for finding books, tracking what you read and exploring the lives of authors. It runs in Google Colab and is built with Gradio, Gemini and a Vietnamese embedding model.

![Author DNA profile for Jules Verne](docs/images/dna-profile.png)

**In the library:** 370 books · 243 authors · 49 genres · 66 author profiles

## Features

### 🏠 Home and search

The home page shows five random books as covers. Click one to see it, or press 🎲 for five others. You can also search by title or author. Typing without Vietnamese accents works (except for `đ`), and results sort by newest, oldest or title.

To narrow things down:

- filter by one or more of the 49 genres
- search with a photo: upload a book cover, click two corners to mark the text, and the app reads it into the search bar

![Home page](docs/images/home.png)

![Search results for Nguyễn Nhật Ánh](docs/images/search.png)

### 🤖 AI Chat

Ask for a recommendation in your own words. Answers are based only on books in the library, and past chats stay in the side panel for the current session.

![AI Chat page](docs/images/chat.png)

### 🧬 Author DNA (Beta)

Each of the 66 profiles combines an author's life events with their books in the library:

- **Life at a glance:** every milestone on a single line
- **Creative gene map:** the topics the author writes about most
- **Similar authors:** ranked by shared topics; click one to open their profile
- **Journey:** an animated timeline you can filter by life events or works

Browse by group (Vietnam, world literature, comics and manga, philosophy and self-help), step through with ◀ ▶, or roll 🎲 for a random author.

![Author timeline](docs/images/dna-timeline.png)

### 📚 My shelf

Save books, record your current page, set a reading status and mark favourites.

![My shelf with sample books](docs/images/shelf.png)

### ⚙️ Settings

Choose the language, light or dark theme, text size, and whether animations play. Your choices are remembered in your browser.

![Settings page](docs/images/settings.png)

## Getting started

You need a Google account and a [Gemini API key](https://aistudio.google.com/apikey).

1. Open `Book Recommender.ipynb` in [Google Colab](https://colab.research.google.com/).
2. In the **Files** panel, upload `books_300.json` to `/content`.
3. In the **Secrets** panel (🔑), add a secret named `GEMINI_API_KEY` and turn on notebook access.
4. Install the dependencies in a new cell at the top:

   ```python
   !pip install -q "gradio>=6" google-genai sentence-transformers easyocr
   ```

5. Select **Runtime → Run all**. The first run also downloads the embedding model.
6. Open the `gradio.live` link printed under the last cell.

The app starts in Vietnamese. To switch, go to **⚙️ Cài đặt → English**.

> **Note:** the `gradio.live` link is public. Anyone who has it can use the app and your Gemini quota while the notebook is running.

## How AI Chat works

```mermaid
flowchart LR
    A[Your question] --> B[Gemini extracts<br/>keywords and author]
    B --> C[Embedding search<br/>top 10 books]
    C --> D[Filter by author,<br/>if one was named]
    D --> E[Gemini writes the answer<br/>from those books only]
```

| Part | Technology |
| --- | --- |
| Interface | Gradio 6, custom CSS and JavaScript |
| Language model | Gemini (`gemini-flash-latest`) |
| Semantic search | Sentence Transformers with `AITeamVN/Vietnamese_Embedding` |
| Text from photos | EasyOCR (Vietnamese and English) |
| Portraits | Wikipedia API |

## Project files

| File | Purpose |
| --- | --- |
| `Book Recommender.ipynb` | The app |
| `books_300.json` | The book data (370 books; the name is from the first version) |
| `AI_ProjectWEEK2_MQ_v2.ipynb` | An earlier version, kept for reference |
| `docs/images/` | Screenshots used in this README |

The app creates `du_lieu_sach.json` when you save your first book to the shelf.

## Adding your own data

**A book:** add an entry to `books_300.json` with a unique `id`.

```json
{
  "id": 371,
  "ten_sach": "Title",
  "tac_gia": "Author",
  "nam": 1941,
  "so_trang": 150,
  "chu_de": ["tiểu thuyết", "tâm lý"],
  "doan_trich": "Short excerpt or paraphrase",
  "tom_tat": "Summary",
  "thoi_ki": "Literary period",
  "trang_thai": "chưa đọc"
}
```

**An author:** add an entry to `DNA_TAC_GIA` in the notebook. Use exactly the same name as `tac_gia` in the book data, and that author's books appear on the timeline automatically.

## Known limitations

- Book summaries, genres and author biographies are in Vietnamese, even when the interface is in English.
- The shelf is one file on the Colab machine. Everyone using the link shares it, and it is lost when the runtime is deleted.
- Chat applies the author filter after picking the 10 closest books, so it can miss some of an author's titles. Use the search bar for a full list.
- The ad banner on the home page is a placeholder.
- The notebook reads its API key from Colab Secrets, so it needs small changes to run elsewhere.
