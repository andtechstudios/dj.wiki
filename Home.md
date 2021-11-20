Use the following grammar to search for tracks.

```
dj <title> [by <artist>] [from <album>]
```

Sometimes a title/artist/album contains reserved words (e.g. `by`, `from`). Enclose the term with quotes to help *DJ* parse such expressions.

```
dj 'stand by me' by ben e king
```

If *DJ* still can't parse your query, use `--track`, `--artist`, or `--album`. Remember to use your shell's quoting rules.

```
dj --track 'stand by me' --artist 'ben e king'
```

or

```7
dj --track='stand by me' --artist='ben e king'
```

# Examples
```
dj just the way you are
dj just the way you are by billy joel
dj one from and justice for all
dj one by fuzz
dj 'cowboys from hell' by pantera from 'cowboys from hell'
dj 'girl from ipanema' by getz
dj 'stand by me' by ben e king
```