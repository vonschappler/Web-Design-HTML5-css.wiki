## Introduction to Web Design:

Before starting, let's draw a thin line which helps to disguinsh to important concepts: **Web Desginer** and **Web Developer**. Here we say this is a thin line because desiging is becoming more easy for developers and vice-versa.

The **Web Designer** is the one who creates the look and feels of a web site while the the **Web Developer** is the one who bring the desing into life (the real website).

The **front-end** developer uses languages such as **HTML**, **CSS** and **JavaScript** which represent the visual aspects of the website.

One of the big reasons for this was the introduction of **flat design**, by Microsfot and Apple. This concept is important because it get rid of the excessive use of shadows and gradients without removing the functionality and beauty of a design. It's simpler and cleaner, making the look and feel of a page a great experience for the user.

<hr>

## Working with Typography:

**Typography is the art and technique of arranging type to make written language readable and beautiful**, making it an importa part of the web design, since most of your content will be text based.

### "**Rules**" of typogrphy:

1. Depending on the typeface, make use of font size between 15 and 25 pixel for the body text. The size depens on the typeface chosen for the design, how much text you have and how much the text needs to stand out in the design.
2. For headlines and titles, make sure to bigger font sizes to give them the importance they should have. There are no size limits for this one, but some of the best practices suggests that we take care to not make it too big preventing the design to get broken

   > The size of the healine will always depend on the typography selected and on how much that should stand over the rest on your design.
   >
   > Keep in mind that when using **huge** font sizes, it's always a good practice to reduce the text boldiness, in order to make the text modern and elegant.

3. The line spacing to improve the lectcure of the website should be something between 120% and 150% of the font size
4. Try to keep the line lenght between 45 and 90 characters, making the line a lot easier to read

   > This can, of course, have some exceptions, on situations when your design makes use of columns to present text to the users.

5. Choose good looking fonts. Below there is a list of some good fonts which can be used for any design:
   1. Sans-serif fonts (neutral, clean, simple, used in modern websites):
      1. Open Sans
      1. Lato
      1. Raleway
      1. Monsterrat
      1. PT Sans
   1. Serif fonts (traditional purposes, storytelling, long reading):
      1. Cardo
      1. Merriweather
      1. PT Serif
6. Remember to chose a font which reflects the look and feel you want for the website
7. Make a decision between sans-serif or serif typeface, base on the contents you wish to display
8. Use always a good and readable font
9. Keep with a single typeface through the whole design proccess
10. Play with different font styles until you find something that matches the look and feel desired for the website

<hr>

## Working with colors:

Colors is an important aspect of any websign. But it's also one of the most difficult aspects to work with, because we have a tendency of picking colors which may distract the users of the website.

### "**Rules**" of colors:

1. Use only one base color. Base color is any color different from **black**, **white** or any **shade of gray**
2. Create darker and lighter shades of the base color, because doing that will provide you with a nice color palette which you can make use to improve your design
3. Use professional tool to create colors in case you wish/need to use more than on base color
4. Use colors to call attention to elements of importance on your website
5. Never chose the coloc black for any design, because this color does not stand that much over other colors, also not making the site appear "natural"
6. Remember to chose the color of your design wisely:
   1. Picking a color for a webdesign can be linked to some psychologic feelings of the target audience:
      > - **Red**: Power, passion, strength, exciment
      > - **Orange**: Cheerfulness, creativity, friendliness, confidence, courage
      > - **Yellow**: Happiness, liveliness, curiosity, intelligence, brightness
      > - **Green**: harmony, nature, life, health, money
      > - **Blue**: Patience, peace, trustworthiness, stability, professionalism, hornor
      > - **Purple**: Power, nobility, wealth, wisdom, luxury, mistery
      > - **Pink**: Romance, passivity, care, peace, affection
      > - **Brown**: Relaxation, confidence, earthiness, nature, durability, reliability

<hr>

## Working with images:

Using images on websites can make them more attactive and create more user engagement, because they make websites convert better.

Most of the times it's necessary to apply text over images, and there are a few techniquest in which this can be done, but the most important of them will be covered in this section.

### "**Rules**" of images:

1. Try to apply an overlay to make text visible over bright images. The most easy color to use is black, because it turns the image darker:
   1. Other colors can be used, and they may result in incredible effects if used properly.
   2. Color gradients as overlays are also used to apply overlays on images with text above it.
2. Put text in a box is also a good way to make text standout from an image, in the cases where the image needs text over it. It's advised to make use opaque boxes, with some sightly transparency so the image benath the text can still be seen
3. Applying some blur on the image (or in the overlay) also can create some great design where some text needs to be placed over images
4. Apply some floor-fade as overlay, which consists in making the image fading to black at the bottom of it, while the text above the black of the faded area is white

### Some CSS examples of overlays:

1. Overlay the full image

```css
.darken {
  background-image: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)),
    url(YOUR IMAGE HERE);
}
```

2. Text in a box:

```css
text-box {
  background-color: rgba(0, 0, 0, 0.5);
  color: #ffffff;
  display: inline;
  padding: 10px;
}
```

3. Floor-fade:

```css
floor-fade {
  background: linear-gradient(to bottom, rgba(0, 0, 0, 0), rgba(0, 0, 0, 0.6)),
    url(YOUR IMAGE HERE);
}
```

<hr>

## Working with icons:

Icons are important to any websign because if used correctly, they can improve the user experience, because of their power in improving the look and feel of any website.

Keep in mind that icons can also cause the opposite, making users confused if those are not used correctly.

This is then, why a few guidelines are provided:

1. Icons can be used to show features of your website or steps to be achived by the users of your site
1. Icons can also be used for actions and links
  1. The icons should should be reconizable to remove multiple interpretations
  1. Always remeber to label those icons if you have the space to do so
1. Icons are not meant to take the central stage on your design and should be used as a support role on designs
1. Icons can be either images or vectors (also known as icon fonts) - give preference for vector icons, because these won't lose resolution on high scaled viewports

<hr>

## Spacing and Layout:

Let's begin with a quick definition which is important for this matter: **whitespace**. Whitespace is simply parts of your design which don't have any content.

Whitespace is used to create clean layouts providing a nice look and fell, if used correctly. All space between **HTML** elements when used correctly brings improvement to the design. Some guidelines are in place to help you in making a better use of whitespace:

1. Put whitespace between **HTML** elements
1. Put whitespace between **groups of HTML** elements
1. Put whitespace between **website sections**


The use of whitespace even though important, can not be exaggerated, or else the elements wont have any kind of relation between them.

whitespace is also important because they help into defining the visual hierarchy of your design, providing a better organization of your content.

So to better structure your design, think about:

- Where you want your audience to look first?
- How the content's message should flow on your design?
- How to use whitespace to build the desired flow?

<hr>

## User Experience (UX)

When creating a design we should not only consider the UI (user interface) but also the UX (user experience). But, what is UI? What is UX?

**UI (the user interface)** is the presentation of some product. It's related to it's appeal and how it feels for the user.

**UX (the user experience)** is related to the whole experience the user has with a given product.

So when it comes to design, the UI is basicaly what the users will see on their screens while the UX is how they are going to use it.

If we think about a business model, the user experience is common ground in which both the user and the company which is offering some service reach their goals. The same concept is also applied on design!

<hr>

## Inspiration is the key

There is no need to start creating design totally from scratch. It's always a good practice to see what other leading designers are doing rigtht, while taking notes of the pros and cons you find, and then you can start taking any decisions.

The guidelines below should help in the inspiration / brainstorming process...

1. Collect as many designs as possible which appeals great for you
1. Study those designs carefully, trying to achive a better understandment about those collected designs - the questions below can help in this process:
    1. Why those designs called my attention?
    1. Why those designs look good?
    1. Do those designs have something in common? What do they have?
    1. How they were build in terms of code?
1. When you are starting, the best course of action would be "**stealing** like an artist" - this does not mean for you to make full copies of and design, but for you to create your own desings BASED on the desings you like.

<hr>

## "Converting" websites 

Below there are some quick tips about how to convert website view into clicks and possible customers:

1. Build trust with your future customer, by offering them a free gift, like an e-book, for example
1. Provide "strong" CTA buttons where you intend your audience to click - you can make use of this button on multiple places of your website, being carefull not to spam those buttons
1. Make use of strategies to call our audience's attention - usually pop-ups are a good way to do it
1. Remember to inform your audience about the benefits of clicking on your CTA buttons
1. Don't ask for more information than you need, in situations where you wish for example an user to sign up a newsletter all that you need is their name and an email - asking anithing other than that, is totally unecessary
1. Make use of social proof as a persuation technique - tesminoials and clientelle listing helps a lot into creating confidence among your audience
1. Create "urgency" and "scarcity" if you are trying to sell any product

