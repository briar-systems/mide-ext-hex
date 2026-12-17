# mide-ext-hex

A hex view of binary files for [mide](https://github.com/briar-systems/mide). A file holding NUL bytes opens in it in place of a text document, and `Hex: Open File` opens any file in it. Each row is an offset, its bytes in hex, and the same bytes as ASCII. Rows are read from the file only as they come on screen, so a file of any size opens at once.

It is read only, and needs mide 0.2.0 or later, for extension API 1.1.

## The view

```
offset    hex                                                ascii
00000000  7f 45 4c 46 02 01 01 00  00 00 00 00 00 00 00 00  .ELF............
00000010  03 00 3e 00 01 00 00 00  40 10 00 00 00 00 00 00  ..>.....@.......
```

Bytes are colored by what they are:

| class | bytes |
|---|---|
| zero | `00` |
| printable | `21` to `7e` |
| whitespace | tab, line feed, vertical tab, form feed, carriage return, space |
| control | the rest below `80` |
| high | `80` to `ff` |

The cursor moves over single bytes, in the hex or in the ASCII. Beside the rows, the detail shows the bytes at the cursor read as `u8`, `i8`, `u16`, `i16`, `u32`, `i32`, `u64`, `i64`, `f32` and `f64`, little and big endian. Whole numbers are shown exactly at every size, `u64` and `i64` included. An `f32` is shown in the fewest digits that read back as the same `f32`. Choosing a row of the detail copies its little endian value, and the offset row copies the offset.

A project keeps the byte the cursor was on, and opens the file there again.

## Go to

`g`, or the Go to button, takes an offset:

| written | goes to |
|---|---|
| `4096` | offset 4096 |
| `0x1000` | offset 0x1000 |
| `+16`, `+0x10` | 16 bytes after the cursor |
| `-16`, `-0x10` | 16 bytes before the cursor |

`_` may part digits. An offset past either end goes to the first or the last byte.

## Search

`/`, or the Search button, looks from the cursor to the end of the file, then from the start back to the cursor. It reads the file a megabyte at a time, between the editor's frames, and `n` looks again from the byte after the cursor.

| written | looks for |
|---|---|
| `de ad be ef`, `deadbeef` | those bytes |
| `7f ?? 4c 46` | those bytes, `??` matching any byte |
| `"cafe"` | the text in the quotes |
| `hello world` | that text, as it is not hex bytes |

## Settings

In the `[<account>/hex]` table of the settings file, or the Settings view:

| setting | default | what it does |
|---|---|---|
| `width` | `16` | bytes in a row: `8`, `16` or `32` |
| `ascii` | `true` | show the bytes as ASCII beside the hex |

## Working on it

The parts that do not need the editor are in `hex/`, each a mevl file with its unit tests in `test/unit/`:

| file | what it is |
|---|---|
| `hex/rows.mevl` | a row's offset, hex and ASCII, as parts with cursor stops |
| `hex/tone.mevl` | the class of a byte and its color |
| `hex/value.mevl` | the bytes at the cursor as each kind of number |
| `hex/goto.mevl` | reading an offset to go to |
| `hex/search.mevl` | a search fed one chunk at a time |

`main.mevl` puts them in the editor, and `test/*.test` are its scripts for `mide ext test`, each beside the `.out` it should give.

```
mevl run --use . test/unit/all.mevl     the unit tests, from the repository's root
mide ext test .                         the scripts, against their .out files
mide ext dev .                          load it in your editor from the clone
```

## License

MIT, see `LICENSE`.
