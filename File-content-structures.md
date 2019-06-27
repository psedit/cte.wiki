To store the current state of an opened file in memory, a datastructure called piece table is used. For an explanation of the default implementation, see [this](https://en.wikipedia.org/wiki/Piece_table) page.

# Piece Table
As is shown on the aforementioned page, piece tables are ordinarily ordered with characters as their smalles unit. In our implementation, however, pieces consist of a certain number of lines of text, delimited with a `\n` (newline character). These lines are stored in blocks stored in a block list. Each piece represents a certain number of lines from a particular block and by ordering these pieces in a list, a file can be constructed and manupulated.

## Pieces
The pieces are implemented as Python dataclasses with the following structure:

```
@dataclasses.dataclass
class Piece:
    piece_id: str
    block_id: int
    start:    int
    length:   int
    owner:    str
```

The `piece_id` is a UUID used to identify individual pieces. The `block_id` is the id of the block containing the piece's content. The `start` and `length` are used to determine which lines in the block are represented by a particulat piece. As might be obvious from the name, `start` indicates the starting line---starting from 0---and `length` indicates the number of lines starting from `start` which are represented by the piece. Finally, `owner` is either equal to an empty string or equal to the user which owns this piece. Why this is important is explained on the [following](https://github.com/psedit/cte/wiki/The-Filesystem-Service#locks) page.

## Table
These pieces are ordered in a list. The ordering determines the positions of the represented lines in the eventually constructed file.
```
[
    Piece("817254c0-ebb9-418b-8970-b663cef2816b", 0, 0, 2, "")
]
```

## Block list
Blocks are simply lists of strings. Accessing and storing these blocks can be done using a dictionary called the block table.
```
{
    0: ["file\n", "content\n"]
}
```