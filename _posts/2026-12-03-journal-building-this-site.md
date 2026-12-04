---
title: "Journal: Building This Site"
date: 2026-12-03 19:41:00 +0800
tags: [Journal, Jekyll]
description: "How I rebuilt this site with an LLM, gave its header a typewriter that types Japanese the way a real person does, and still don't know how to use it."
---

I don't know what motivated me to rebuild this site.

It has actually been online for several months, but I don't know how to write things. I cannot even believe those trash words were written by me. (I have deleted them, though.)

I think I should "have something, defined by me, to present myself", not a hobby, but something indispensable.

So I thought of the github.io site.

At first, I just wanted to give this site a new visual.

I prompted the LLM with ZCode to re-create the look of my site. I said: don't make it garish, keep it simple, and add a "dark mode" switch. The model I use is GLM-5.3-Flash.

Well, after it gave me a prototype, I found myself realizing something: the AI is very powerful at designing a frontend.

It didn't give me a rough design; it even read entries I had written and gave a simple design that fuses "terminal style" and a cursor.

So why not design around that cursor?

I prompted the LLM to add a typewriter effect that repeatedly types something and deletes it. It looks really cool, and you can see it at the top of the page.

But I wasn't satisfied that it just typed something directly. It should type like a real human.

For English, the animation is simple, just typing. For Japanese, it's impossible to type Kanji directly — it must show Kanas first, then convert them into Kanji.

I prompted the LLM again, and it gave me several solutions. The solution is simple: give two versions of a sentence — one in Kana, and one in Kanji to replace it; for Kana that doesn't need to be replaced, leave it empty.

So that's the final look. Like a real human typing English and Japanese.

And I found out that Jekyll also has SEO plugins, so I spent hours configuring them. Now this site really looks like it matters.

But I fell into nothingness again, because I don't know how I can use this site.
