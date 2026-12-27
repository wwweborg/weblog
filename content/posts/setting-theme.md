+++
date = '2026-12-26T20:53:40-05:00'
draft = false
title = 'Setting up the theme'
description = 'Configure the site header'
tags = ['Style']
+++

Before you start creating anything, you have to give your site its identity. In the root of the project, look for the `hugo.toml` file. Inside you'll find this:

```toml
baseURL = 'https://wwweblog.netlify.app/'   # Your site's URL
locale = 'en-US'    # Language
title = 'Weblog'    # Name in the browser tab
```

The capsule doesn't explicitly show the name of the blog, so if you change `title` to your blog's name, it won't show up in the header, only in the browser tab. If you want to change the name that appears in the header, look for:

```toml
[params]
  handle = '@yourname'  # Name in the header
  avatar = '/images/avatar.webp'    # Avatar URL
```

* Change `@yourname` to your username on any social network, or just your name.
* `/images/avatar.webp` is the path to the avatar. A `160x160 px` image in `WebP` format is recommended. The file goes in the `static` folder.

## Site links
In `menus.main` go all the internal links of the site, in this case the **home** page, the **blog** page and the **about me** page. The block looks like this:

```toml
[menus]
  [[menus.main]]
    name = 'Home'   # Tooltip and menu name
    pageRef = '/'   # Link
    weight = 10     # Order
    [menus.main.params]
      icon = 'home'     # Icon

  [[menus.main]]
    name = 'Blog'
    pageRef = '/posts'
    weight = 20
    [menus.main.params]
      icon = 'book-open'

  [[menus.main]]
    name = 'About'
    pageRef = '/about'
    weight = 30
    [menus.main.params]
      icon = 'user'
```

* The icons are in `assets/icons/`. The name you put in `icon` is the exact name of the icon file in the `icons/` folder, without the `.svg` ending.

## Social media links
You can add as many social media icons as the header supports. In `menus.social` go all the links to your social media, in this case **GitHub**, **Instagram**, **Threads** and **LinkedIn**. This is the block:

```toml
  [[menus.social]]
    name = 'GitHub'     # Name of the social network
    url = 'https://github.com/wwweborg/weblog'  # URL
    weight = 10         # Order
    [menus.social.params]
      icon = 'github'   # Icon

  [[menus.social]]
    name = 'Instagram'
    url = 'https://instagram.com/yourname'
    weight = 20
    [menus.social.params]
      icon = 'instagram'

  [[menus.social]]
    name = 'Threads'
    url = 'https://threads.com/yourname'
    weight = 30
    [menus.social.params]
      icon = 'threads'

  [[menus.social]]
    name = 'LinkedIn'
    url = 'https://linkedin.com/yourname'
    weight = 40
    [menus.social.params]
      icon = 'linkedin'
```

{{< callout type="info" title="Useful tip" >}}
As I mentioned before, the icons used here are from the [Meteor Icons](https://meteoricons.com/) library.
{{< /callout >}}
