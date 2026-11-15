---
title: How to render a masto post
layout: post.liquid
is_draft: true
published_date: "2026-11-20 00:00:00 +0100"
---

## Meta bit you might not care for

I thought I will not write about tech because being a tech person and
especially excited-about-tech-person felt embarassing. But something
flipped now. There is certain counter-culture because of *waves hands*
what is happening. I like reading about programming, it's comforting,
it makes me think that somebody still knows stuff and likes to do
it. And I often long for some info, any info, I grew to appreciate
soft documentation.

So in this post I'll try to write something useful.

## Context

I am working on a
[not-so-secret](https://smol.birb.site/@charlag/statuses/01M7EA3GWGXMGGRNZYA8KF48AB)
fedi client, mostly for fun. It is in Rust, it uses egui (at least for
now, it is getting sloppy). So I had to figure out 3 things:

 - how masto formats posts
 - how to parse HTML in Rust
 - how to render rich text in egui
 
 ## How Mastodon formats post
 
 Mastodon (probably following GNU Social/Friendica at the time) uses
 HTML to render posts. It kind of makes sense but there are a few
 oddities.
 
[Official
Documentation](https://docs.joinmastodon.org/api/guidelines/#formatting)
says that we can expect `<p>`, `<br>`, `<a>` and `<span>`. In reality
there are also:

  * `<em>`
  * `<strong>`
  * `<del>`
  * `<ul>`
  * `<li>`
  * `<blockquote>`
  * `<code>`

But let's concentrate on the "basic" set for now.

`<p>` denotes, as you can imagine, paragraphs. Or, rather, blocks of
text/places where you would break the line. It can have pretty much
anything inside of it but other than "break the line here" it's not
very notable.

TODO: `<br>`

Links come in multiple varieties and, somewhat surprisingly, they can
also contain other items.

"Regular" short links will just contain the link text. You probably
want to give them some color/underline.

Example:

```html
Here is a link <a href="https://example.com">example.com</a>
```

Mastodon breaks longer links into multiple parts. Inside the `<a>`
there will be 3 spans, like:

```html
<a href="https://example.com/page/that/is/very/long">
  <span class="invisible">https://</span>
  <span class="ellipsis">example.com/page</span>
  <span class="invisible">/that/is/very/long</span>
</a>
```

You can read the [official
docs](https://docs.joinmastodon.org/api/guidelines/#links) for it. I
am not a big fan of cutting the links short (mostly for security
reasons) and I will probably not implement it. Chopping protocol in
the beginning might be okay though.

Mentions (of actors, those with `@`) are links with `u-url` and
`mention` classes
([doc](https://docs.joinmastodon.org/spec/microformats/#mention)). Notably
it does not include the preceding `@` symbol so you might have to fix
it yourself. You probably want to
make sure these ones are distinct from normal links. TODO: sidenote
about microformats.

Example:

```html
Today, <span class="h-card"><a href="https://server.org//@someuser"
class="u-url mention" rel="nofollow noopener"
target="_blank">@<span>someuser</span></a></span> and I are going to
blow some shit up!
```

Hashtags are mostly like mentions in that they are links with
preceding `#` not included in a span. They have `mention` and
`hashtag` classes.

Example:

```
<a href="https://cupoftea.social/tags/Interrail" class="mention
hashtag" rel="nofollow noopener"
target="_blank">#<span>Interrail</span></a>
```

For rendering links you probably want to make sure that the whole
anchor tag is rendered as a clickable target, even if there are items
inside of it. Depending on how you render things you might need to set
a link style for the whole range (see
[Tusky](https://codeberg.org/tusky/Tusky/src/commit/200a308eb3ce28848d7eed91fae50ac756aafb23/app/src/main/java/com/keylesspalace/tusky/ui/statuscomponents/text/MastodonHtmlText.kt#L82-L93),
also
[here](https://codeberg.org/tusky/Tusky/src/commit/200a308eb3ce28848d7eed91fae50ac756aafb23/app/src/main/java/com/keylesspalace/tusky/ui/statuscomponents/text/html/AnnotatedStringHtmlHandler.kt#L279-L288)). In
my egui project I render posts via `egui::text::LayoutJob`. I set a
baseline `egui::TextFormat` and I overwrite some parts of it for
specific components. So if there are items inside the link they will
get the link style plus possibly their own. I need to be careful but
HTML structure is forgiving enough where it hasn't been a problem so far.
