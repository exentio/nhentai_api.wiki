`Nhentai().book_category(book_id)`

Gets the category of the book, either `manga` or `doujinshi` (afaik).

Returns a `str`.

Example:

```python
>>> Nhentai().book_category(177013)
'manga'

>>> Nhentai().book_category(177014)
'doujinshi'
```