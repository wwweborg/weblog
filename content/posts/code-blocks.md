+++
date = '2026-12-27T01:25:09-05:00'
draft = false
title = 'Code Blocks'
description = 'Insert code blocks'
tags = ['Code']
+++

For developers, code blocks are one of the most important things. If you saw the previous posts, you'll know why.

## Inline code
The most basic thing for code is inline code. It's that text in a monospace font inside a small rectangle, like a highlight. Inline code is written with a single backtick at the start and at the end of a short piece of code.

```md
This is `inline` code
```

This is `inline` code.

## Code blocks
On the other hand, **code blocks** are written with three backticks plus the name of the language, and the code goes inside them.

````md
```javascript
const greeting = "Hello, world!";

console.log(greeting);
```
````

And this is how it looks:

```javascript
const greeting = "Hello, world!";

console.log(greeting);
```

## Code tabs
Weblog has a shortcode called **Code tabs**, which lets you put several snippets in a single block:

```
{{</* code-tabs */>}}
  {{</* code-tab title="Python" lang="python" */>}}
  print("Hello!")
  {{</* /code-tab */>}}

  {{</* code-tab title="JavaScript" lang="js" */>}}
  console.log("Hello!");
  {{</* /code-tab */>}}
{{</* /code-tabs */>}}
```

And this is how it looks:

{{< code-tabs >}}
  {{< code-tab title="Python" lang="python" >}}
  print("Hello!")
  {{< /code-tab >}}

  {{< code-tab title="JavaScript" lang="js" >}}
  console.log("Hello!");
  {{< /code-tab >}}
{{< /code-tabs >}}
