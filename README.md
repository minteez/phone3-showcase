# Phone (3) Digital Experience: Unofficial Showcase

An interactive, single-page virtual showroom for the **Nothing Phone (3)**. Explore the design, play with a simulated Glyph Matrix, browse the camera system and specs, and read how the phone came to be.

**Live site:** `https://YOUR-GITHUB-USERNAME.github.io/phone3-showcase/`

> **This is an independent, unofficial fan project.** It is not affiliated with, endorsed by, or sponsored by Nothing Technology Limited. Nothing, Phone (3), Glyph and related names, logos and trademarks belong to their respective owners.

## Features

- **Hero and design showcase** with a Black / White colour switch
- **Story timeline** covering how Nothing started and the road to Phone (3)
- **Glyph Matrix playground**: a simulated 25×25 dot display with Ripple, Spiral, Analog clock, Battery ring and Draw modes
- **Technology and features** cards
- **Camera explorer**: switch between lenses and colours using product photos
- **Specs explorer** with tabbed categories
- **Comparison tool**: Phone (3) vs Phone (2)
- **Image gallery** with an accessible lightbox (keyboard arrows and Esc)
- **FAQ accordion**
- Responsive layout, mobile menu, smooth scrolling, scroll-triggered animations, back-to-top button
- Respects `prefers-reduced-motion` and `prefers-color-scheme`

## Tech stack

- HTML5, CSS3 and vanilla JavaScript, all in a single `index.html`
- [GSAP](https://gsap.com/) + ScrollTrigger for scroll animations (loaded from cdnjs)
- [Lucide](https://lucide.dev/) icons (loaded from cdnjs)
- Google Fonts: Space Grotesk and Doto
- Product images embedded as optimised WebP data URIs, so no extra files are needed

## Run locally

1. Download or clone the repository.
2. Open `index.html` in a browser, **or** serve it locally:

   ```bash
   python3 -m http.server 8000
   ```

   Then visit `http://localhost:8000`.

An internet connection is needed for GSAP, Lucide and the fonts. The page still works without them, just with fewer animations and icons.

## Deploy on GitHub Pages

1. Put `index.html` in the root of the repository.
2. Go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute or two the site is live at the URL above.

## Accuracy and demos

- Specifications and dates were compiled from publicly reported launch coverage and Wikipedia, not from an official spec sheet. Battery size is reported as 5,150 mAh (global) and 5,500 mAh in some regions. Always confirm details on the [official Nothing website](https://nothing.tech) before buying.
- The Glyph Matrix playground and the camera explorer are **simulations and illustrations only**. They do not run on, or control, a real phone.
- All data is sample or publicly reported information. There is no checkout, payment processing, database or backend. Buy buttons link to Nothing's official website.

## Sources

- Wikipedia: [Nothing Phone 3](https://en.wikipedia.org/wiki/Nothing_Phone_3), [Nothing (company)](https://en.wikipedia.org/wiki/Nothing_(company)), [Carl Pei](https://en.wikipedia.org/wiki/Carl_Pei) (text available under CC BY-SA)
- Launch coverage from 9to5Google, Android Authority, PetaPixel, GSMArena and Wallpaper*

## Image credits

Product images of the Nothing Phone (3) were supplied by the site owner and remain the property of Nothing and their respective owners. They are shown for illustration only. If you reuse this project, make sure you have the right to use them, or replace them with your own.

## Credits

Designed and developed by **Developer Minteez**

- Portfolio: [minteez.lovable.app](https://minteez.lovable.app)
- Instagram: [@sudo.minteez](https://www.instagram.com/sudo.minteez)
- YouTube: [@thecubermint](https://www.youtube.com/@thecubermint)

## License

Choose a license for the code (for example MIT) and add a `LICENSE` file. The license covers the code only, not the Nothing product images or trademarks.
