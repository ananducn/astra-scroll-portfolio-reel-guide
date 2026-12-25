# Astra cooked. Build the reel.

Build a scroll-controlled portfolio and show it on a laptop in a dark studio. Steps 5–7 cover the reel.

![A retro computer coming apart](preview.webp)

**See it live:** [anandu-cn-scroll-portfolio.vercel.app](https://anandu-cn-scroll-portfolio.vercel.app). Scroll slowly and watch the computer come apart.

> **Note:** My live site is built with Next.js and has extra sections. This guide builds a simpler version with plain HTML, CSS and JavaScript. The scroll animation works the same way, so you haven’t missed a step.

**Want the interactive version?** Download [ASTRA-Full-Guide.html](ASTRA-Full-Guide.html) and open it in your browser. It has a slider that takes the computer apart and a copy button for every prompt.

## 1. Make one shot

I used Seedance 2.6 Flash in ElevenLabs at 1080p, 16:9, for six seconds. Copy the original prompt below as one block. Each generation can vary. For the closest match, keep the original 120 frames if you already have them. Check your credit estimate before generating. You can also use a six-second landscape clip you already own.

**Original video prompt**

```text
Single continuous cinematic motion design shot for a developer's portfolio. A striking small retro-futurist desktop computer floats weightless in the exact center on a pure near-black seamless studio background. The whole iconic object is visible, fills 62 percent of frame height. A chunky vermilion orange rounded enamel shell, graphite ventilation fins, black curved CRT glass with a glowing warm ivory terminal chevron and underscore symbol, tactile ivory key switches and machined silver details. No branding, letters or words. Beautiful photoreal industrial design, warm orange edge light, cool white specular highlights. Start on the assembled computer at three quarter front view. Very slowly orbit right in one continuous confident product film move. As the camera moves the computer smoothly separates into an orderly exploded view: orange casing panels slide apart, glass screen and inner boards separate in precise layers around a glowing central processor with fine gold circuitry. All parts remain suspended, beautifully aligned and fully visible with generous dark space around the silhouette. End on the exploded view. No cuts, no shake, no smoke, no people, no text overlays.
```

## 2. Split the clip

Save the clip as `clip.mp4` in a new project folder. With FFmpeg installed, open a terminal there and run both lines. On Windows you can create the `assets/frames` folder manually and run just the FFmpeg line.

**Terminal · macOS / Linux**

```bash
mkdir -p assets/frames
ffmpeg -i clip.mp4 -vf "fps=20,scale=1280:720:flags=lanczos" -frames:v 120 -c:v libwebp -quality 86 -start_number 0 assets/frames/%03d.webp
```

Check that you have 120 files, from `000.webp` to `119.webp`. If you have fewer, adjust the frame count and last index in the next step.

## 3. Connect the scroll

I used GPT-6 Astra for the function that selects a frame. Here’s a reusable prompt for building the whole page. Fill in the brackets and give it to your coding assistant in the project folder.

**Portfolio prompt**

```text
Build a complete, responsive scroll-controlled portfolio for [YOUR NAME], a [ROLE] based in [CITY]. Use index.html, style.css, scroll.js and app.js. Make it work by opening index.html locally. Use vanilla JavaScript, CSS and canvas. I already have 120 images at assets/frames/000.webp through 119.webp, each 1280 × 720. Use those files as the animation.

VISUAL DESIGN
Use a near-black hero (#101010), ivory text (#FFF4E4), and orange accents (#FF512E). Use a bold Helvetica-style sans serif with tight spacing for headlines and small monospace type for labels. Put a terminal symbol and my name at top left, with Work, About and Contact at top right. Add a thin divider. Keep the design spacious.

HERO
Create a 390svh section on desktop and 320svh in portrait. Inside it pin a 100svh stage with position sticky and top 0. Center the heading in the upper part of the screen. Place the computer below it on a 1280 × 720 canvas. Keep the image aspect ratio intact. Ease the scale down as the parts separate so the outer panels stay visible on phones. Blend the canvas edges into the dark background. At the bottom show my location on the left, a circular orange scroll arrow in the middle and a three-digit frame counter with a progress line on the right.

SCROLL LOGIC
Use the supplied scrollFrame function if available. Calculate progress = clamp((window.scrollY - sectionTop) / (sectionHeight - stageHeight), 0, 1). Return 0 if the travel distance is zero or negative. Draw Math.floor(progress * 119). Display the frame number as index + 1. Scrolling down separates the computer. Scrolling back up reassembles it. Holding still must freeze the image. Do not autoplay, use a timer or hijack native scrolling.

COPY AND TIMING
Frames 000–042 show “[YOUR NAME].” with “[YOUR ROLE]” above and “Scroll to explore” below. Frames 043–086 show “How I build.” with “[YOUR STACK]” above and “Keep scrolling” below. Frames 087–119 show “My work.” with “WEB / MOBILE / DESKTOP” above and “See my work” below. Use an orange full stop. Fade and slide the headings by about 15px near each boundary. Reverse the transitions naturally on upward scroll.

PERFORMANCE
Draw frame 000 immediately on load. On scroll and resize, schedule one render per requestAnimationFrame. Preload five frames ahead in the current direction. Limit the cache to about 22 frames. Ignore stale image loads so fast scrolling cannot paint frames out of order. Keep the last good frame visible while loading. For reduced motion, show a static hero with no long scroll section.

BELOW THE HERO
Transition into a warm cream Selected work section with two projects [PROJECT A] and [PROJECT B]. Give each a short description and a keyboard-accessible detail view. Add an About section using [BIO] and a Contact link to [PROFILE URL]. Use only the information I provide.

Return the complete files and a folder tree. Verify the start, midpoint, end, reverse scroll, mobile layout and reduced motion. At 50% progress the zero-based index should be 59 and the counter should show 060 / 120.
```

*See the actual frame function*

**scroll.js**

```javascript
function scrollFrame(scrollY, sectionTop, sectionHeight, viewportHeight, frameCount) {
  const count = Math.floor(frameCount);
  const distance = sectionHeight - viewportHeight;

  if (count <= 1 || distance <= 0) return 0;

  const progress = Math.max(0, Math.min(1, (scrollY - sectionTop) / distance));
  return Math.floor(progress * (count - 1));
}
```

## 4. Test it

Open `index.html`. Scroll halfway and stop. The computer should hold its pose. Scroll up and it should reassemble. Check the crop on a phone, then test your project and contact links.

If the animation stays still, check the file names, folder paths and your device’s reduced motion setting. A static hero is intentional when reduced motion is enabled.

## 5. Frame the reel

Capture one desktop screenshot and four phone screenshots of your site at different scroll positions. Generate a desk image or use a photo of your own laptop. Leave space above it for the headline.

**Desk image prompt**

```text
Shoot a highly photorealistic cinematic vertical 9:16 product photograph in a DARK avant-garde industrial creative studio at midnight. The single hero is an open graphite titanium laptop, almost straight on from slightly above the keyboard, very slightly from its right. It sits on a dark charcoal honed concrete workbench. The large unbranded laptop dominates the image; its 16:9 flat widescreen display fills 89-92% of the photo width, horizontally centered and at 48% of the total image height. All four corners of the display are clearly visible within the photo. Screen turned off, completely uniform blank black, unobstructed flat screen with no glare or graphics, no notch. Thin graphite bezel, precise edges. Its own integrated premium keyboard with individual softly white-backlit keys, beautiful machined metal palmrest, large trackpad, laptop base visible. No other computers, no separate keyboard. Upper third is NEGATIVE SPACE of a dark matte charcoal textured concrete wall, very subtle atmospheric cobalt-blue glow on the left and soft shadow of diagonal architectural light from a high window on the right. No objects or lines crossing the center of the upper third. Deep black shadows and cinematic low key lighting but accurately expose hardware. A cool electric blue practical light OFF CAMERA to left creates a beautiful crisp cobalt rim along the edge of the laptop, especially the silver keyboard deck and the stone table, while thin warm orange edge light from the right subtly catches its opposite edge. In the near foreground, a partial crop of expensive black over-ear studio headphones on bottom left with a bright orange coiled audio cable curving across the slate surface; leave the laptop completely unobstructed. Premium real hardware photography with tactile detail, dramatic moody dark contrast, crisp metal edges, natural perspective, tasteful minimal studio styling. NO lamps, NO wood, no monitor stand, no plants, no neon wall signs, no visible windows, no text, captions, symbols or brands.
```

## 6. Animate the screen

Give your coding assistant the desk image, screenshots, logo and frames folder. Replace the handle and example headline with your own branding. The four screen corners depend on your specific photo.

**Motion design prompt**

```text
Create a 12-second seamless 1080×1920 motion-design reel with one HTML file, CSS and plain JS. Use my desk photo as a fixed background. Mark the four inside corners of the laptop display, then project a 1280×720 HTML scene into that quadrilateral using a CSS matrix3d homography. Clip everything inside the display. Add subtle blue light spill on the keyboard with a gentle camera push-in. Use an editorial headline in cream and italic orange on a dark concrete wall and add the comment prompt below it, “Astra cooked.” and “Comment ASTRA for the full guide”. Use my brand colour for the keyword.

Animate a softly moving cobalt-blue aurora on canvas. Start with a short title, then morph into a glass terminal icon. At 2s click with a cursor and open a tilted, glass-edged window showing my portfolio screenshot. Between 3.3 and 6s, scrub through my 120 WebP frames as the window moves toward the camera. At 6.4s show “One scroll.” and bring in four phone mockups with real mobile screenshots from four sides. Fly through the middle. From 8.1 to 9.5s animate a glass progress meter to 100%. Finish on my logo and handle at 10.5s. Ease into the opening frame by 12s.

Implement a deterministic async render(t) function in seconds. Wait for image decode before capturing any frame. Use Playwright at 1080×1920 to capture 360 frames at t = n / 30, numbered 0.jpg through 359.jpg. Ensure the desk, fonts and first frame are loaded before the first capture. Return the HTML, JavaScript and capture script. Explain where to place my files. No unlicensed assets.

Set the headline above the screen, in heavy cream sans serif with “cooked.” in italic orange serif. Set ASTRA on a small orange tag rotated −3 degrees. Center my mascot on an orange square alongside [YOUR HANDLE] in cream below the laptop keyboard. Keep both labels and the handle visible from the very first frame through the last. Keep the full composition clear of the right-side Reel controls. Use a gentle, reversible 7% push-in on the studio scene. Match the computer’s size and position as you cut from the website screenshot into the frame sequence. Keep the loop smooth by returning to the opening title in the final quarter-second.
```

## 7. Add sound and export

Use original sound effects or make an instrumental track. Put the 360 capture files in `shots` and your audio beside that folder as `sound.wav`.

**Audio prompt**

```text
12-second instrumental tech reel. Warm, airy ambient synth chords under crisp UI pops at the start, a mouse click and low whoosh at 2s, a cascade of mechanical clicks building through 6s, a stereo glass sweep, accelerating ticks to 9.5s and a clean, two-note logo chime. Short natural decay, no vocals.
```

**Export with FFmpeg**

```bash
ffmpeg -framerate 30 -i shots/%d.jpg -i sound.wav -t 12 -c:v libx264 -crf 16 -pix_fmt yuv420p -c:a aac -b:a 224k -movflags +faststart reel.mp4
```

Check the first second, the click, the phone sweep and the loop on your phone. Confirm that the headline and keyword stay readable. Prepare the message you’ll send people who comment.

---

[@codewithanandu](https://www.instagram.com/codewithanandu/) · Kerala, India
