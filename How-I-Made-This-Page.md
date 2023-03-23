#### Welcome to the Website Project's Wiki

## Inspiration 

This website was largely inspired by [mubasic.com](https://mubasic.com/), a website design by [Oimachi](https://www.oimachi.co/about), a duo of Webflow experts based in Denmark. 

Mubasic's colourful one-page site, is a music library for children with interactive elements, audiovisual components and animations.

I did however find some issues with the site: It is not accessible to screen-reader users.

* Titles for example, are animated. A screen reader would read 'Follow us' letter by letter: 

  F -- O -- L -- L -- 0 -- W -- U -- S. 

* The Q&A is divided in 2 sections, the questions to one side and the answers to the other. In this type of layout the screen reader reads all the questions first followed by a rendition of all the answers.

I found that very disappointing. [A survey by gov.uk](https://accessibility.blog.gov.uk/2016/11/01/results-of-the-2016-gov-uk-assistive-technology-survey/) visitors revealed that 29% of their users rely on screen readers. That is a big chunk of people left out.

## Usability & Accessibility
I made sure my page was:
* Fully responsive. No faults at any screen sizes.
* You can navigate through through the page with the keyboard.
* No issues screen readers.

## Page Layout

The page is divided into four modules or sections:

```javascript
<main class="modules__all">
        <div class="module module__intro">
        ...
        </div>

        <div class="module module__studio">
        ...
        </div>

        <div class="module module__music">
        ...
        </div>

        <div class="module module__coding">
        ...
        </div>
    </main>
```
On screens up to 980px wide content is displayed vertically. For bigger screens I used CSS grid layout:

```javascript
@media screen and (min-width: 980px) {
  .modules__all { 
    display: grid;
    grid-template-columns: 1fr 1fr;
  }

  .module__intro { /* top left */
    grid-row: 1;
    grid-column: 1;
  }
  .module__studio { /* top right */
    grid-row: 1;
    grid-column: 2;
  }
  .module__music { /* bottom left */
    grid-row: 2;
    grid-column: 1;
  }
  .module__coding { /* bottom right */
    grid-row: 2;
    grid-column: 2;
  }
} 
```
## Menu Bar (or the lack of)

* A menu bar was redundant on screen sizes where grid layout was used.

* On mobile screens  it would have added unnecessary complexity. Scrolling was opted as an easy way of navigating such a small page.

## Content 

My aim was to design a visually appealing site with images, audio samples with big text and loads of colour.

* Prominent informative titles.
* Appealing colour combinations with sufficient contrast.
* Big fonts.
* No walls of words. Plain language and short sentences.

## Palette
![#F9F871](https://placehold.co/60x30/F9F871/F9F871.png) `#F9F871`

![#FF659D](https://placehold.co/60x30/FF659D/FF659D.png) `#FF659D`

![#6666e5](https://placehold.co/60x30/6666e5/6666e5.png) `#6666e5`

![#246D7C](https://placehold.co/60x30/246D7C/246D7C.png) `#246D7C`

![#56BB91](https://placehold.co/60x30/56BB91/56BB91.png) `#56BB91`

## Resources 
* Janine (Ginny) Redish, Letting Go of the Words: Writting Web content that Works, 2nd Edition, 2012.
* Steve Krug, Don't Make Me Think, Revisited, 3rd Edition, 2014.
* Caroline Jarret, Gerry Gaffney, Forms that Work: Designing Web Forms for Usability, 1st Edition, 2008.
* ColorSpace, <https://mycolor.space/>.
* WebAIM, WAVE: Web Accessibility Evaluation Tool, <https://wave.webaim.org>










