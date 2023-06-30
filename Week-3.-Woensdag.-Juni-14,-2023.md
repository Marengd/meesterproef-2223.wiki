<br>

###### 'Een dag in het teken van het schrijven van code'.
### 'Een dag in het teken van het schrijven van code''.
Vandaag lag mijn focus opnieuw volledig op coderen. Na het voltooien van het formulier, ben ik begonnen met het opzetten van een dynamisch "tooltip" component. Dezelfde kennis die ik heb toegepast bij het dynamisch creëren van dit "tooltip" component, heb ik gebruikt om de componenten voor de detailpagina van de planten eveneens dynamisch op te zetten.

<br>
<br>

###### 'Het opzetten van het tooltip component'.
### 'Het opzetten van het tooltip component'.
Stefan heeft me geholpen met het opzetten van dynamische componenten. Deze kennis heb ik toegepast bij het creëren van een dynamisch tooltip component, waarbij het tekstveld waarin de "tip" wordt beschreven dynamisch is opgezet. Dit kan bijvoorbeeld afkomstig zijn vanuit een CMS.

<br>

``` js
import React from "react";

import styles from "./formtip.module.scss";

import Text from "../Text/Text";

const FormTip = ({ description }) => {
  return (
    <section className={styles.tooltip}>
      <section className={styles.tooltip__content_wrapper}>
        <section className={styles.tooltip__icon}></section>
        <Text
          className={styles.tooltip__description}
          modifier={["small", "white"]}>
          {description}
        </Text>
      </section>
    </section>
  );
};

export default FormTip;
```

<br>
<br>

###### 'Het opzetten van de componenten voor de detail pagina'.
### 'Het opzetten van de componenten voor de detail pagina'.
Het werken volgens een 'component-based' bestandsstructuur zorgt voor overzichtelijkheid in de code, omdat de code die verantwoordelijk is voor een bepaald component, binnen dat component verborgen is. Een detailpagina bestaat bijvoorbeeld uit vier componenten, een detailpage header, een detailpage header image, een detailpage article en een accordion.

<br>



``` js 
import DetailpageHeader from "../DetailpageHeader/DetailpageHeader";
import DetailpageArticle from "../DetailpageArticle/DetailpageArticle";

import Accordion from "../Accordion/Accordion";

import styles from "./detailpage.module.scss";

const Detailpage = ({ dictionary }) => {
  const data = {
    title: "Alocasia Zebrina",
    subtitle: "Alocasia Zebrina",
    url: "https://planturl.com",
    difficulty: "Eenvoudig te onderhouden.",
    origin: "Azië",
    description: "Korte beschrijving."
  };
  return (
    <main className={styles.detailpage}>
Expand All
	@@ -20,6 +22,11 @@ const Detailpage = ({ dictionary }) => {
        <DetailpageArticle title="Herkomst" content={data.origin} />
        <DetailpageArticle title="Moeilijkheidsgraad" content={data.difficulty} />
        <DetailpageArticle title="Beschrijving" content={data.description} />

        <Accordion title="Voedingsbehoefte" content ="Korte beschrijving."></Accordion>
        <Accordion title="Voedingsbehoefte" content ="Korte beschrijving."></Accordion>
        <Accordion title="Voedingsbehoefte" content ="Korte beschrijving."></Accordion>
        <Accordion title="Voedingsbehoefte" content ="Korte beschrijving."></Accordion>
      </section>
    </main>
  );

```

``` scss
.detailpage {
    background-color: var(--color-white);

    &__section {
        width: 100%;

        details {
            border-bottom: 1px solid var(--color-black);

            &:first-of-type {
                border-top: 1px solid var(--color-black);
            }
        }
    }
}
```

``` js

        <header className={styles.detailpageheader} style={{ backgroundColor: backgroundColor }}>
            <article className={styles.detailpageheader__content_wrapper}>
                <DetailPageHeaderImage onColorExtracted={handleColorExtracted}></DetailPageHeaderImage>
                <Title title={"h2"} className={styles.detailpageheader__title}>
                    {data.title}
                </Title>
                <Title title={"h4"} className={styles.detailpageheader__subtitle}>{data.subtitle}</Title>
            </article>
        </header>
    );

```

``` scss 

    .detailpageheader {
    margin-bottom: var(--M-spacer);

    display: grid;

    place-items: center;

    width: 100%;
    height: 90dvh;

    background-color: $detailpageheader-background-color;

    &__content_wrapper {
        padding: 0 var(--L-spacer);

        width: 100%;
    }  

    &__subtitle {
        margin-bottom: var(--XS-spacer);

        font-weight: 500;
    } 
}

```


``` js

const DetailpageHeaderImage = ({ data, onColorExtracted }) => {
    const imgRef = useRef();

    const isGreen = (rgb) => {
        const [r, g, b] = rgb;
        return g > r && g > b;  // Check if green is the dominant color.
    };

    useEffect(() => {
        const img = new window.Image();
        img.src = imgRef.current.src;
        img.crossOrigin = 'Anonymous'; // Important if your image is hosted on another domain.
        img.onload = function() {
            const colorThief = new ColorThief();
            let colors = colorThief.getPalette(img, 5);  // Extract 5 dominant colors from image.

            const nonGreenColors = colors.filter(rgb => !isGreen(rgb));  // Filter out the green color shades.

            let colorToUse;
            if (nonGreenColors.length > 0) {
                // If there are non- green colors, use the most dominant one.
                colorToUse = nonGreenColors[0];
            } else if (colors.length > 1) {
                // If all dominant colors are green, use the second most dominant color.
                colorToUse = colors[1];
            } else {
                // If there's only one color and it's green, use it.
                colorToUse = colors[0];
            }

            const hex = rgbToHex(colorToUse);
            console.log(`Rgb value: ${colorToUse}`);
            console.log(`Rgb value in hex: ${hex}`);
            onColorExtracted(hex);
        };
    }, []);
Expand All
	@@ -26,11 +46,10 @@ const DetailpageHeaderImage = ({ data, onColorExtracted }) => {
        <figure className={styles.detailpageheaderimage}>
            <Image
                ref={imgRef}
                src="/images/testplant_2.jpg"
                alt="Picture of the plant 'vrouwentongen' in a pot"
                quality={100}
                fill={true}
            />
        </figure>
    );
Expand All
	@@ -43,4 +62,4 @@ function rgbToHex(rgb) {
    }).join('');
}

export default DetailpageHeaderImage;

```

``` scss

.detailpageheaderimage {
  position: relative;

  width: 100%;
  height: 100%;

  @media screen and (max-width: 35em) {
    margin-bottom: var(--page-padding);
  }

  img {
    width: 100%;
    height: 100%;

    object-fit: cover;
  }
}

```




``` js
const DetailpageArticle = ({ title, content }) => {
    return (
        <article className={styles.detailpagearticle}>
            <Title title="h4">{title}</Title>
            <Text>{content}</Text>
        </article>
    );
```

``` scss
    .detailpagearticle {
    margin: 0 var(--S-spacer);
    padding-bottom: var(--M-spacer);
}

.detailpagearticle:last-of-type {
    padding-bottom: var(--XL-spacer);
}
```


``` Js
import Title from "../Title/Title";
import Text from "../Text/Text";

import styles from "./accordion.module.scss";

const Accordion = ({ title, content }) => {
    return (
        <details className={styles.accordion}>
            <summary>
                <div className={styles.accordion__icon}>
                    <div></div>
                    <div></div>
                </div>
                <Title title="h3">{title}</Title>
            </summary>
                <Text>{content}</Text>
        </details>
    );
};

export default Accordion;
```

<br>

``` scss
.accordion {
    --icon-size: 1.2rem;
    --icon-transform-duration: 0.25s;

    padding: var(--L-spacer);
    width: 100%;

    summary {
        list-style: none;
        display: flex;
        align-items: center;

        &::-webkit-details-marker {
            display: none;
        }
    }

    &__icon {
        position: relative;
        margin-right: var(--M-spacer);
        width: var(--icon-size);
        height: var(--icon-size);

        div {
            position: absolute;
            background-color: var(--color-black);
            transition: transform var(--icon-transform-duration), opacity var(--icon-transform-duration);

            &:nth-child(1) {
                top: calc(50% - 1px);
                width: 100%;
                height: 1.5px;
            }

            &:nth-child(2) {
                left: calc(50% - 1px);
                width: 1.5px;
                height: 100%;
            }
        }
    }

    &[open] .accordion__icon div:nth-child(2) {
        transform: rotate(90deg);
        background-color: transparent;
        transition: 0.25s;
    }
}
```

<br>





<br>
<br>