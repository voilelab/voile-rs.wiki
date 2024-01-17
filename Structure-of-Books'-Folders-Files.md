## Folder structure

### `voile_data_dir`

The directory voile_data_dir serves as a repository for various books.

```
[voile_data_dir]
├─ [book_dir]
...
```

### `book_dir`

#### pdf/epub

For the pdf/epub book type, there will be a single epub/pdf file accompanied by a detailed JSON file.

```
[book_dir]
├─ pdf/epub
├─ details.json
```

#### txts/imgs

The txts/images book type may contain multiple text/image files.

```
[book_dir]
├─ txt/jpg/gif/png
├─ ...
├─ details.json
```

#### details.json

Each details.json file provides optional metadata for a book:

```
{
  "title": String, default: book_id
  "language": String, default: empty
  "description": String, default: empty
  "author": String, default: empty
  "tags": []String, default: empty list
  "book_cover": String, default: first image file in the folder
  "book_type": String, default: none
  "nsfw": Bool, default: false
}
```

Note: All fields are optional, with default values specified where applicable.

