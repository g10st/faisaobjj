# Faisão BJJ Amarante

<a href="https://g10st.github.io/faisaobjj/"><img src="docs/preview.webp" width="100%" alt="The Faisão BJJ website on desktop and mobile: the section 'Jiu-jitsu que transforma vidas' on desktop, and the weekly class timetable on a phone."></a>

Website for **Faisão BJJ**, a jiu-jitsu academy in Amarante, Portugal, with an inclusive programme for children on the autism spectrum. The site is in Portuguese.

**Live site:** [g10st.github.io/faisaobjj](https://g10st.github.io/faisaobjj/)

## What's on the page

| Section | Content |
| --- | --- |
| Hero | Who the academy is for, and the call to book a free trial class |
| O projeto | The inclusive programme and its four focus areas: emotional regulation, motor coordination, self-esteem and social interaction |
| Modalidades | Five classes, from age 2 to adults, including a women's class |
| Horários | The weekly timetable. On phones it scrolls sideways, so every day stays readable |
| Conquistas | National and international competition results |
| Galeria | Photos from training and competitions |
| Contacto | Location, phone, email, social links and a WhatsApp button to book a first class |

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The published page (GitHub Pages). Same content as `Faisao BJJ.dc.html`, plus the page title, description, language and share metadata |
| `Faisao BJJ.dc.html` | The editable source: the page written as a React component, rendered in the browser by `support.js` |
| `support.js` | Small runtime that loads React 18 (and Babel, when a component needs compiling) from unpkg at pinned versions with subresource integrity, then renders the page |
| `Faisao BJJ Amarante.html` | A standalone copy with every image inlined (about 3.5 MB), for sharing as a single file |
| `assets/` | Photos, logo and timetable image used by the page |
| `uploads/` | Original image uploads |
| `docs/preview.webp` | The preview image above |

Type is set in Anton, Oswald and Barlow from Google Fonts.

## Run it locally

The page loads `support.js` and the images by relative path, so serve the folder rather than opening the file directly:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Publishing

GitHub Pages serves `index.html` from the root of `main`. The empty `.nojekyll` file tells Pages to serve the files as they are, without running Jekyll.

After editing `Faisao BJJ.dc.html`, copy the changes into `index.html` and keep the metadata block at the top of its `<head>`.

## Credits

Photos and logo © Faisão BJJ. Design and code by [Marco Silva](https://github.com/g10st).
