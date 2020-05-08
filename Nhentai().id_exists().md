`Nhentai().id_exists(book_id)`: Checks the existence of a book by ID. Returns `bool`.

Usage example:
```
from nhentai import Nhentai
nh = Nhentai()

nh.id_exists(177013)
```
Output: `true`

```
from nhentai import Nhentai
nh = Nhentai()

nh.id_exists(200000)
```
Output: `false`

```
from nhentai import Nhentai
nh = Nhentai()

nh.id_exists("qtgothgf")
```
Output: `false`