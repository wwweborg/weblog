+++
date = '2026-12-26T21:58:36-05:00'
draft = false
title = 'Writing in Markdown'
description = 'Write your posts with the simple Markdown syntax.'
tags = ['Markdown']
+++

One of the great advantages of **Hugo** is being able to write your posts in **Markdown**. Writing posts in pure **HTML** is a headache. Markdown is about the easiest thing there is among markup languages.

## Headings and subheadings
In HTML we got used to `<h1>` through `<h6>`. In Markdown you only need to put some number signs at the start.

```markdown
# H1       <!-- <h1> -->
## H2      <!-- <h2> -->
### H3     <!-- <h3> -->
#### H4    <!-- <h4> -->
##### H5   <!-- <h5> -->
###### H6  <!-- <h6> -->
```

# H1
## H2
### H3
#### H4
##### H5
###### H6

That's right, you just repeat the number sign as many times (or levels) as each heading represents.

## Paragraphs
You just write plain text, with nothing at the start.

```text
Lorem Ipsum is simply dummy text of the printing and typesetting industry.
```

## Lists
In Markdown you can create lists in different ways. Pick the one you like the most or feel comfortable with.

### Unordered lists
There are two ways to create unordered lists, with asterisks `*` and with hyphens `-`.

```md
* Item 1
* Item 2

- Item 3
- Item 4
```

* Item 1
* Item 2

- Item 3
- Item 4

You can also nest items. In Markdown you just indent with a tab.

```md
* Item 1
* Item 2
    * Item 2.1
    * Item 2.2
```

* Item 1
* Item 2
    * Item 2.1
    * Item 2.2

### Ordered lists
It is the same as unordered lists, but with numbers.

```md
1. Item 1
2. Item 2
```

With indentation

```md
1. Item 1
2. Item 2
    1. Item 2.1
    2. Item 2.2
```

1. Item 1
2. Item 2
    1. Item 2.1
    2. Item 2.2

## Quotes
Quotes are the simplest thing there is, you just put a greater-than sign `>` at the start of a sentence.

```md
> Lorem Ipsum is simply dummy text of the printing and typesetting industry.
```

> Lorem Ipsum is simply dummy text of the printing and typesetting industry.

You can also add an author:

```md
> Lorem Ipsum is simply dummy text of the printing and typesetting industry.
>
> — John Doe
```

> Lorem Ipsum is simply dummy text of the printing and typesetting industry.
>
> — John Doe

## Images
Unlike lists or quotes, inserting an image takes a few more steps, but it's still easy.

```md
![Alt text](https://images.pexels.com/photos/761005/pexels-photo-761005.jpeg)
```

![Alt text](https://images.pexels.com/photos/761005/pexels-photo-761005.jpeg)

## Links
Inserting a link is exactly the same process as inserting an image, except it doesn't have the exclamation mark `!`.

```md
[Linked text](https://gohugo.io)
```

[Linked text](https://gohugo.io)

## Tables
I'd say the most complicated thing in Markdown is creating tables, since even a simple table needs a lot of symbols. This is an example:

```md
| Product  | Category   | Quantity | Price  |
| :------- | :--------: | -------: | -----: |
| Notebook | Stationery |       12 |  $4.50 |
| Pen      | Stationery |       30 |  $1.20 |
| Folder   | Office     |        5 | $12.00 |
```

| Product  | Category   | Quantity | Price  |
| :------- | :--------: | -------: | -----: |
| Notebook | Stationery |       12 |  $4.50 |
| Pen      | Stationery |       30 |  $1.20 |
| Folder   | Office     |        5 | $12.00 |
