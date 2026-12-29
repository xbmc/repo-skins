# ReBOXed

**BOX, renewed for today's Kodi.** A skin for Kodi 21 Omega and 22 Piers.

BOX was my skin of choice years ago. Then Kodi kept moving, BOX stayed behind, and I spent several major versions
installing every new release, opening the skin list, and closing it again with the face of someone checking the
fridge for the fourth time in case food has appeared. It never did. So, in a fit of nostalgia and poor time
management, I decided to make my own version and, while I was at it, to finish it to my taste. My taste turned out
to have a lot of opinions.

ReBOXed is a renewal of **BOX**, the skin created by **DjCisco**. The idea, the design and all the hard work are his.
I'm basically the guy who found a classic car in a barn, changed the tyres and then couldn't stop adding cup holders.
Many thanks to him, and apologies for the cup holders.

![Home](resources/screenshot01.jpg)

## The one rule

**The original look is the default; everything new is optional.** If you install it and touch nothing, you should
get BOX more or less as you remember it. If something looks different, that's probably me breaking something by
accident, not a design decision. Every new feature waits behind a setting, so you only meet my bad ideas if you go
looking for them.

## What I added (the cup holders)

**Home**

- Library widgets and rows done with Kodi's own lists, without background services or helper add-ons. Mostly
  because I didn't know how to write a service, and it turned out I didn't need one.
- Two widgets per menu, which move on by themselves if you stare at one for too long. If one row is empty, the
  other takes its place; if both are, the row says so, instead of showing you a nicely framed void and letting you
  wonder whether the TV has frozen.
- Each widget can show its name above the row, and you can rename it. The original said "Recent" and left you to
  guess recent *what*. I guessed wrong for years.
- Rows on the left or on the right (ending neatly under the clock), and their name on either side, always lined up
  with the first or last item. I spent an entire afternoon on a few pixels. I regret nothing.
- An optional **front page** (*Portada*), item information on home and an optional **Search** entry in the main menu.
- Optional **Explore** pages for movies, TV shows and music: one big tile and eight rows each, for when you can't
  decide what to watch and want to not decide in style. Open a film's information there and the page dims behind
  it, so you can read the plot instead of eight rows of posters peeking through it.
- New widget types: top rated, movie sets, TV shows with new episodes.
- An optional **background trailer**: you stop on a film or a show, three seconds later its local trailer starts
  playing behind everything. Yes, the thing I complain about on streaming services. Turns out I only hate it when
  they do it. It even has its own volume (100, 75, 50 or 25%), so a trailer doesn't shout at you at the volume you
  chose for a whispered drama; Kodi's volume comes back when it ends.

**Looks**

- Tiles you can tweak to exhaustion: shape, corner radius, borders, shadows, where the text goes.
- Looks ("Original BOX" and "JD's Look", which is just how I like it, named after me because modesty was not
  available that day), background colours and textures, scanlines included, for that 1987 arcade feeling.
- Two accent colours: Kodi's *Colours* paint the text, Kodi's *Theme* paints the focus bars and frames. Mix them
  freely. Orange text with blue bars? Your living room, your rules.
- Picking the *JD's Look* theme applies my whole setup in one go, once. After that it's yours: change anything,
  nothing snaps back. Regret it? Skin settings > General > "Restore the original BOX look". Kodi won't let a skin
  touch the font, so if you want the full experience, pick *Cinema* yourself. I believe in you.
- Seven font sets. Seven. Including a Unicode one (Arial) for other alphabets, because the original fonts only
  spoke Latin and I didn't want to leave anyone reading little squares.
- Media flags for HDR10, HDR10+, Dolby Vision and HLG, newer codecs, and age ratings for 17 countries, with a
  second country in case the first one has no opinion about your film.

**Games**

I don't even play games on my TV. I just couldn't stand an empty panel.

- Game lists of launcher add-ons (Advanced Kodi Launcher, Advanced Emulator Launcher) get the movie poster views:
  box art, year, description, their fanart as background, and the game's screenshot when there's no description.
- No launcher? Plain game folders in Kodi's Games window get the same views. Kodi doesn't look for artwork there, so
  the skin does: put the images in a hidden `.art` folder inside the games folder, named after the **whole** file:
  - `.art/Contra (USA).nes.tbn` for the box art,
  - `.art/Contra (USA).nes-snap.tbn` for the screenshot,
  - `.art/Contra (USA).nes-fanart.tbn` for the background.

  Why hidden? Because Kodi 22 lists every file in a folder, images included, and a skin can't tell it not to. Kodi
  does skip anything starting with a dot, so the images hide there and the folder shows games and only games. (If
  you switched on *Show hidden files*, well, you asked for it.)

  Yes, with the `.nes` in the middle. Kodi 21 doesn't know `.nes` is an extension, so it won't take it off, and a
  skin can't either. Kodi 22 does know: turn off *Show file extensions* and the names come out clean. The image
  names stay the same, so nothing to rename when you upgrade.
- Home widgets pointing at a folder of games can show them as posters (*Poster layout*), with the same `.art` images.
- Got Advanced Kodi Launcher? The widget chooser offers its *Favourites*, *Recently played* and *Most played* as
  ready-made rows (under add-on content), with the launcher's own box art. Any other launcher list works too as a
  user path: copy its `plugin://` address and the posters come along.

**Everything else**

- Search uses Kodi's Global Search, like the default skin does, but dressed in ReBOXed clothes instead of borrowing
  Estuary's. It does not listen to Back until it has searched everything, so the screen tells you it is still at it.
- Windows for Up Next, video versions and extras.
- Chapter marks on progress bars, a "Live" badge, and notifications that float instead of pushing the whole
  interface out of the way.
- Scrolling text options (always, while browsing, off). I learned the hard way that scrolling text makes Kodi
  redraw the entire screen every frame: my TV was working at 73% CPU to show me a film title that didn't fit.
- A few Kodi 22 extras: readable audio codec names, audio and subtitle languages, HDR detail.
- English, Catalan and Spanish for the new texts. Other languages keep the original BOX translations, so you may
  find a sentence in English here and there. Sorry, I only swear fluently in three.

**About the memory.** With the original look it seems to use around 40% less memory than BOX 6.4.2 did on Kodi 18.
I measured it several times because I assumed I had done something wrong. I probably still have, just not there.
Most of the credit goes to Kodi getting better over the years, not to me.

The full list, with less nonsense, is in [changelog.txt](changelog.txt).

## The font that wasn't ours

BOX's titles used a font called MC360. It looked like the Xbox 360 because it *was* the Xbox 360's: Convection, made
by Ascender for Microsoft, renamed by some skinner around 2007 and handed down from skin to skin ever since, like a
borrowed lawnmower nobody remembers borrowing. Its licence doesn't allow giving it away, so it had to go. Thanks to
ronie from Team Kodi for the detective work.

I tried seven free fonts. **Saira Semi Condensed** won: it takes the same room as the old one, so no title had to
squeeze, and it is just as square and robotic, which is the whole point of a skin that dreams of being a games console
from 2005. The other six were lovely too, but seven font sets is already more than any person needs.

![Convection, before, and Saira Semi Condensed, now](docs/fonts-convection-vs-saira.png)

## Requirements

- **Kodi 21 Omega** or **Kodi 22 Piers**.
- *Optional:* Global Search (`script.globalsearch`) for searching; the first time you press Search the skin offers
  to install it.
- *Optional:* Up Next (`service.upnext`) for the next-episode windows, and local trailers (`movie-trailer.mkv`
  next to the film, or any local file your library has as the trailer) if you want the background trailer.
  Online trailers (YouTube links) are skipped on purpose.
- *Trailer tip:* H.264 plays everywhere. AV1, which YouTube downloads love, stutters on many TVs and boxes; I found
  out with 1,336 of them. If tinyMediaManager fetches your trailers, its *Custom parameters for yt-dlp* setting
  can ask for H.264:
  `-f bv*[vcodec^=avc1][height<=720]+ba[acodec^=mp4a]/b[height<=720] -S vcodec:h264,res:720`

## Installation

1. Download `skin.reboxed-x.y.z.zip` from the [latest release](../../releases/latest).
2. In Kodi: **Settings → Add-ons → Install from zip file**, and pick the zip.
3. **Settings → Interface → Skin → ReBOXed.**
4. Then either leave it as it is, or open **Settings → Skin settings** and say goodbye to your evening. I won't judge;
   I lost several months that way.

## Things worth knowing

- **It's a 720p skin**, like the original. Kodi scales it to your screen, and on my 4K TV it looks fine to me, but I
  also think the scanlines look good, so take that with a pinch of salt.
- **Old BOX settings are not imported.** The add-on id is different (`skin.reboxed`), so it starts from scratch.
- **The skin used to have its own search too.** It was retired in 7.1.0: Kodi gives skins no way to encode what you
  type, so *Law & Order* found nothing and *Fast + Furious* turned into *Fast Furious*. Global Search does the job
  properly, so there was no point in reinventing the wheel with a square one. The
  [KodiDevKit](https://forum.kodi.tv/showthread.php?tid=385216) checker now reports no errors for Kodi 22. For Kodi 21
  it lists the Kodi 22 extras as unknown, which they are: they live in a file Kodi 21 never loads.
- **It has been tested against my own library, my own TV and my own very specific habits.** If you do things in a
  way I never thought of, you will probably find a bug I didn't. Congratulations, and sorry.

## Support

This is a personal project that I'm sharing in case someone else also misses BOX. **It comes as is, and I don't
offer support or maintain it for others**: issues and pull requests may go unanswered, not out of rudeness, but
because my free time is already spoken for (mostly by this skin, which says a lot about me). You're very welcome to
fork it and make it yours. If it breaks, you now own the pieces, and I wish you the best of luck with them.

## Licence

[Creative Commons Attribution-Share Alike 3.0](LICENSE.txt), like the original BOX. The fonts keep their own licences
(see `fonts/licences`): all of them are under the SIL Open Font License except Geo Sans Light, by the late Manfred
Klein, the thin letters of the original BOX. Luc Devroye, who now looks after Manfred's collection, allowed it in the
skin as long as [his licence terms](https://luc.devroye.org/fonts-103734.html) are followed. If you take the font
elsewhere, those terms apply, not this skin's.
