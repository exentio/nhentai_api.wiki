`Nhentai().book_tags(book_id, return_string = False)`  

Gets all the tags of a book, the result is alphabetically sorted.  

Returns a `list` if the ID is the only parameter; instead if `return_string` is set to `True`, it returns a `str`.  

Example:
```python
>>> Nhentai().book_tags(310837)
['artbook', 'bunny girl', 'full color', 'lingerie', 'nudity only']

>>> Nhentai().book_tags(310837, True)
'artbook, bunny girl, full color, lingerie, nudity only'
```