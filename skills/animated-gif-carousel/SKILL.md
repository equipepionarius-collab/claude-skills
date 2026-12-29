---
name: animated-gif-carousel
description: "Turns a real test, study or set of figures into LinkedIn and Instagram content: a written post, an animated GIF carousel (4:5) in the brand's colours, a keyword call to action (\"message me TEST\") and the guide to send in reply. Use it for \"make a LinkedIn post with a GIF\", \"a carousel with my data\", \"an Instagram-style GIF\"."
---

# Social post + animated GIF carousel

Produces a post that shows real expertise (test, analysis, advice) from verified data, with an animated visual and a way to start conversations. For a static carousel script, use `carousel-copywriter`.

## Non-negotiable rules

1. **True figures only.** Each number comes from the test, a file or a cited source. What comes from a third party is attributed ("according to the testimonial"). Nothing is rounded to the point of changing its meaning.
2. **No personal data** in the post or visual: no email, device name, unauthorised customer name, or screenshot with private information.
3. **Drafts only.** Claude publishes nothing, sends no message and schedules no post without explicit approval for that specific post. With a scheduling tool connected, create drafts.
4. **No copying** of a third party's brand, visual or text. Quote one short sentence at most, in quotation marks, with the source.
5. **No promise** the tool or the AI does not keep: show what was obtained, including failures.

## Step 1: Material

Ask for or gather: the main result in one figure, 3 to 5 facts with figures, what failed or surprised, the comparison with the common belief (viral claim, tool's promise), practical advice, the expertise to highlight, the brand's colours, typeface and logo.

## Step 2: LinkedIn post

Structure (1,300 to 2,000 characters):

1. **Hook** on 1 or 2 lines: the figure or the viral promise, then "I wanted to check".
2. **Context** in 2 sentences.
3. **What I got**: 3 lines starting with "→", each with a figure.
4. **What I take from it**: 3 numbered points.
5. **Useful advice**, concrete, doable today.
6. **Question** to the reader.
7. **Keyword call to action**: "Send me a connection request, then message me 'KEYWORD'. I will send you..."
8. 3 to 5 hashtags.

For Instagram: same substance, a shorter caption (800 characters), call to action "Comment KEYWORD".

Run the text through `humanizer` if it is installed.

## Step 3: Slides

8 to 10 slides, one idea per slide:

| Type | Use |
| --- | --- |
| Hook | Slide 1: big figure and question |
| Steps | The protocol, revealed step by step, with ✓ or ✗ |
| Figure | One result, with an animated counter |
| Bars | A trend or breakdown, with animated bars |
| Comparison | Two columns, A against B |
| List | Numbered advice |
| Analysis | The expert's opinion and areas of expertise |
| Call to action | Last slide: the keyword |

Show the script and get it approved before producing the visual.

## Step 4: Produce the GIF

Target: 800 × 1000 pixels, looping, about 4.5 seconds per slide, under 5 MB.

- **Any system**: Claude writes a short program in the session (for example Python with Pillow) that draws each slide in the brand's colours, then assembles the frames into a looping GIF. Export a PNG of each finished slide as well.
- **Windows, ready-made generator**: the French version includes a PowerShell generator driven by a JSON file. See [post-reseaux-gif](https://github.com/equipepionarius-collab/equipe-pionarius/tree/main/skills/post-reseaux-gif). Its documentation and field names are in French.
- **No code possible**: deliver a PDF carousel from the slide script.

**Look at every preview image** before delivering: cut text, overlap, spelling mistake, wrong figure. Shorter text is the best fix for a crowded slide.

## Step 5: Keyword reply guide

Write the message to send to people who write the keyword: one-line thanks, what they need, numbered steps, the version "with an AI", the useful link, "reply to this message if you get stuck".

## Step 6: Deliver

- the LinkedIn post and Instagram caption, ready to copy;
- the GIF and its previews;
- the reply guide;
- the list of figures and their sources, for checking;
- if a scheduling tool is connected: the drafts created, with their link, and nothing published.

LinkedIn sometimes displays a GIF without animation, so the post's text must work on its own.
