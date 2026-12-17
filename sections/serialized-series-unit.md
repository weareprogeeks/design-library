# The serialized series unit: a locked frame, one variable, a counter

Source: instagram.com/setupsai, studied 2026-12-17. Every observation below cites the post code and, where it comes from a video, the frame time. The account study with the full evidence table is in `sources/setupsai.md`. This file is the technique only: what to build, never a layout to trace.

The account runs one daily numbered series, "Powerful websites you should know (part N)", about 1,240 parts deep, each reel 12.7 to 13.1 seconds. Six consecutive posts (parts 1235 to 1240) and three older ones (parts 1087, 1175, 1239) share the same frame. The design lesson is not the desk or the font. It is that a body of work can be made to read as one object, and that a locked frame is what does it.

## 1. The locked frame, one variable
The composition never moves: same camera position, same desk, same keyboard, same monitor at the same angle, same three props, same title position (`DhAfdi0B-OI`, `Dg98AQbg8NM`, `Dg41d5CNbmr`, `DeZQO9KPa6U`, `Da2j_4VpeNK`). Only two things change between posts: what is on the screen, and the part number.

Mechanics, measured on the 372 by 643 frame:
- Title block sits at about 42 percent of frame height, centred, and occupies about 70 percent of the frame width and 9 percent of its height. Slightly above middle, which is where the eye lands first on a vertical frame.
- The demo fills the frame edge to edge, with a thin mat of the desk left at the top (about 1 percent) and bottom (about 4 percent).
- Everything else is identical frame to frame, including the position of the hands.

Why it works: the constant does the recognising and the variable does the news. A visitor learns the frame once and then only has to read the difference, which is the cheapest possible way to make a growing body of work feel like a single designed thing rather than a feed.

Use it when: a portfolio index, a journal, a drop or edition series, a case-study grid, a changelog, an "our work" page with more than six entries.

## 2. The counter as a brand asset
"(PART 1240)" is set in the same face, same weight, same size as the headline, in parentheses, on the third line. It is not a small label. At part 1,240 it does three jobs at once: it proves volume, it promises continuity, and it makes a single post feel like an instalment of something bigger.

Mechanics:
- Put the number in the display lockup, not in a corner tag.
- Keep the format fixed: same word, same brackets, no "vol.", no leading zero, no date.
- Increment visibly. A number that reaches four digits is a proof statement on its own.

Use it when the series is genuinely ongoing and you will keep feeding it. A counter that stops at 7 is worse than no counter: it advertises that the project died.

## 3. The framed window as hero
The demo is a screen recording of the real site, and the browser chrome is kept: title bar, tabs, URL, in every demo frame (`Dg98AQbg8NM` 0.55, `Dg41d5CNbmr` 0.55). The recording is cropped to the vertical frame rather than re-composed, so what you see is what a browser showed.

Why it works: chrome is evidence. A rendered mock-up of the same screen would look more designed and prove less. The retained window edge says "this exists, right now, in a real browser", which is the whole promise of the series.

Use it when: selling a tool, a utility, a simulator, a generator, an actual product. Build the hero as a window, not a floating screenshot: keep the frame edge, keep the URL, keep a real cursor if there is one. Drop the chrome when the promise is craft rather than function, because a browser window around a luxury hero reads as a screenshot instead of a photograph.

## 4. Rotating colour world inside a constant neutral frame
The account has no palette of its own. The screen supplies the colour world for the day and the desk supplies the constant: warm mid-brown wood, black hardware, and one small saturated patch from an LED matrix panel that changes with the post (orange-red in `Dg98AQbg8NM`, green in `DeZQO9KPa6U`). Title type stays white in every single frame.

This is the same temperature logic as `type-color/palette-recipes.md`: the neutral frame is the paper, the work is the colour, and the accent is allowed to change because the ground does not.

Mechanics: fix the ground (one warm neutral, one near-black), let the content carry saturation, keep display type achromatic so it survives any background.

## 5. The lockup type recipe
Three centred lines, all caps, one weight, one size, white, leading around 0.92, tracking slightly tight, with a soft dark drop shadow so it survives a busy photograph underneath (`DhAfdi0B-OI` 0.02, `Dg41d5CNbmr` 0.03).

Line structure that makes it work:
- Line 1: the category claim, the longest line ("POWERFUL WEBSITES").
- Line 2: the benefit, shorter ("YOU SHOULD KNOW").
- Line 3: the counter, in brackets, shortest.
The stack narrows line by line, so the block reads as a shape rather than a paragraph.

The face reads as a heavy near-geometric grotesque, wide-ish rather than condensed, round counters, flat terminals. Archivo Black, Inter Black and Helvetica Now Display Black are the same territory. Marked as a reading, not a measurement: the reel never names the font.

CSS shape:

```css
.series-lockup {
  font-family: "Archivo Black", Inter, sans-serif;
  text-transform: uppercase;
  text-align: center;
  font-size: clamp(28px, 7.2vw, 84px);
  line-height: 0.92;
  letter-spacing: -0.01em;
  color: #fff;
  text-shadow: 0 2px 18px rgba(0,0,0,0.55), 0 1px 2px rgba(0,0,0,0.35);
  max-width: 70%;
  margin-inline: auto;
}
```

Check the lockup at 320px wide before shipping it: three caps lines at 0.92 leading can collide on a narrow column, and a shadow tuned for a photograph is invisible on a flat field.

## 6. The 13-second structure, mapped to a page
The reel spends its first beat on the hook card with the site already visible on the monitor, then cuts to the demo and stays there (`DhAfdi0B-OI` 0.02 hook, 0.35 to 0.92 demo). No explanation, no talking head, no bullet list, no outro. About 1.5 seconds of frame, 11 seconds of proof.

Page translation:
- First screen: the locked title card with the real thing already visible behind it, not a headline over an abstract gradient.
- Everything below: the thing itself, in use, at the size it is actually used.
- No "how it works" band that restates what the demo shows.

## 7. Caption grammar (and what it says about tile copy)
Every caption is the same sentence with a swapped clause: series name, part number, one benefit clause starting with a verb, then two or three narrow hashtags. "Powerful websites you should know (part 1239) play a Spider-Man-style game right in your browser #spiderman #gaming" (`Dg98AQbg8NM`). Lowercase throughout, no emoji in the body, no call to action.

His own first comment under every post is the same two words and a smile, "You're welcome", which is the CTA moved out of the caption (`Dg98AQbg8NM`, `Dg41d5CNbmr`, `DeZQO9KPa6U`).

Transfer: a tile caption that names the series, the number, and one verb-led benefit tells a scanning visitor everything without a description paragraph. Keep the CTA out of the caption and in the first reply, or on the page itself.

## 8. Build to be sent on, not just liked
Shares run at 22 to 56 percent of likes across the sampled posts: 22.1K shares on 64.9K likes (`Dg98AQbg8NM`), 86.9K on 159K (`Dg41d5CNbmr`), 89.6K on 302K (`Da2j_4VpeNK`), 7,965 on 35.9K (`DeZQO9KPa6U`). Comments stay low in comparison, 19 to 567.

The counts in a reel's action column are likes, comments, reposts, shares; the save count is not shown. An earlier draft of this file read the fourth number as saves and built the section title on it. The argument survives the correction but changes shape: a share means someone sent this to a specific person, which is a stronger signal than a private save, and it points at the same design consequence.

The series is a utility, so people keep it rather than react to it. The design consequence for a site: give the visitor something they can take away in one glance, exact and complete, rather than something that makes them feel something and leave. A named technique, a number, a working link, a copyable snippet.

## Where this does not belong
A luxury showcase site is not a content feed, and a visible "part 1,240" counter on a concept site reads as content farming. Split the technique:
- The locked frame with one variable: use it. It is the strongest thing here for a portfolio index or a drop series.
- The counter: use it only for a real, finite series (chapters, editions, drops, a numbered collection) where the number means something to the visitor. Never as volume proof.
- The browser window: use it only where function is the promise. A browser frame around a couture hero undercuts it.
- The all-caps three-line lockup over a busy photograph: use it sparingly, once per page, and only when the photograph is dark enough at the centre for white type to hold.

## Checks
- Screenshot two entries of the series side by side: is the difference the content, or did the frame drift?
- Cover the title: does the frame still read as one series?
- Cover the content: is the title block still legible over the busiest frame it will ever sit on?
- Does the counter point at a series that will still be running in six months?
- Would someone send this page to one named person? If not, the utility is not sharp enough yet.
- On a 320px column, do the three lines still sit apart?
