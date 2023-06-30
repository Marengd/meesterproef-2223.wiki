<br>

###### 'Voorstel om de eerstvolgende ontmoeting te verzetten'.
### 'Voorstel om de eerstvolgende ontmoeting te verzetten'.
Vandaag ben ik gestart met een voorstel, rekening houdend met mijn teamgenoten. We hebben ons werk vorige week donderdag namelijk gepresenteerd aan onze opdrachtgever Mariska, en volgens de planning zouden we komende donderdag weer een presentatiemoment met haar hebben. Het leek me een goed idee om haar niet weer naar de vierde etage van het Theo Thijssenhuis te laten reizen voor een presentatiemoment dat niet veel zal verschillen van de vorige, gezien de korte tijd ertussen. Mijn voorstel is om door te werken tot vrijdag en haar dan de prototypes per mail te sturen. 

Op die manier kan ze deze op haar eigen gemak testen, van feedback voorzien en die feedback meenemen naar het eerstvolgende presentatiemoment dat daarna plaatsvindt.

<br>

###### 'Het verzetten van onze eerstvolgende ontmoeting'.
### 'Het verzetten van onze eerstvolgende ontmoeting'.

Nadat ik dit voorstel aan alle teamleden had voorgelegd, heb ik Mariska per mail hetzelfde voorstel gedaan.

<br>

![...](https://github.com/Marengd/meesterproef-2223/blob/main/docs/img/Productbiografie/Wijzigen%20Van%20Afspraak.jpg)

<br>
<br>

###### 'Het opzetten van het formulier'.
### 'Het opzetten van het formulier'.
Daarnaast ben ik verder gegaan met het ontwikkelen van het formulier. We maken gebruik van het framework Next.js en hanteren een 'component-based' bestandsstructuur. Daarom heb ik een component gecreëerd voor dit formulier, waarin ik de volgende HTML heb geschreven.

<br>

``` Js
'use client'

import React from 'react';
import { useFormik } from 'formik';

import styles from "./form.module.scss";

const Form = ({ data }) => {

    const formik = useFormik({
        initialValues: {
            plantNaam: '',
            plantHerkomst: '',
            onderhoudMoeilijkheidsgraad: '',
            waterBehoefte: '',
            waterInterval: '',
            voedingBehoefte: '',
            giftigCheckbox: false,
            giftigAddon: false,
        },
        validate: (values) => {
            let errors = {};

            if (!values.plantNaam) {
                errors.plantNaam = 'Required';
            }
            if (!values.plantHerkomst) {
                errors.plantHerkomst = 'Required';
            }
            if (!values.onderhoudMoeilijkheidsgraad) {
                errors.onderhoudMoeilijkheidsgraad = 'Required';
            }
            if (!values.waterBehoefte) {
                errors.waterBehoefte = 'Required';
            }
            if (!values.waterInterval) {
                errors.waterInterval = 'Required';
            }
            if (!values.voedingBehoefte) {
                errors.voedingBehoefte = 'Required';
            }

            return errors;
        },
        onSubmit: (values, { isValid }) => {
            if (isValid) {
                alert(JSON.stringify(values, null, 2));
            } else {
                console.log('De volgende velden moeten nog ingevuld worden: ', Object.keys(formik.errors));
            }
        },
    });

    console.log(data);
    return (
        <main>

            <section>

                <form className={styles.form} onSubmit={formik.handleSubmit}>

                    <fieldset className={styles.form__fieldset}>

                        <legend className={styles.form__legend}><span>1.</span>Groene Gegevens</legend>

                        <div className={styles.form__input_group}>
                            <label className={styles.form__label} htmlFor="plantNaam">Naam van de plant</label>
                            <span id="plantNaamDesc" className={styles.form__label_description}>Vul hier de naam van de plant in.</span>
                            <input className={styles.form__input_text} type="text" id="plantNaam" aria-describedby="plantNaamDesc" placeholder="Aziatische Lelies" {...formik.getFieldProps('plantNaam')} />
                        </div>

                        <div className={styles.form__input_group}>
                            <label className={styles.form__label} htmlFor="plantHerkomst">Herkomst van de plant</label>
                            <span id="plantHerkomstDesc" className={styles.form__label_description}>Vul hier de herkomst van de plant in.</span>
                            <select id="plantHerkomst" className={styles.form__input_select} aria-describedby="plantHerkomstDesc" {...formik.getFieldProps('plantHerkomst')}>
                                <option value="afrika">Afrika</option>
                                <option value="antartica">Antartica</option>
                                <option value="azie">Azië</option>
                                <option value="australie">Australië</option>
                                <option value="europa">Europa</option>
                                <option value="noordAmerika">Noord Amerika</option>
                                <option value="zuidAmerika">Zuid Amerika</option>
                            </select>
                        </div>
                    </fieldset>

                    <fieldset className={styles.form__fieldset}>

                        <legend className={styles.form__legend}><span>2.</span>Onderhoud</legend>

                        <div className={styles.form__input_group}>
                            <label className={styles.form__label} htmlFor="onderhoudMoeilijkheidsgraad">Moeilijkheidsgraad onderhoud</label>
                            <span id="onderhoudDesc" className={styles.form__label_description}>Vul hier de moeilijkheidsgraad van de plant in.</span>
                            <select id="onderhoudMoeilijkheidsgraad" className={styles.form__input_select} aria-describedby="onderhoudDesc" {...formik.getFieldProps('onderhoudMoeilijkheidsGraad')}>
                                <option value="nietMoeilijk">Niet moeilijk te onderhouden</option>
                                <option value="gemiddeld">Vereist wat ervaring om te onderhouden</option>
                                <option value="heelMoeilijk">Heel moeilijk te onderhouden</option>
                            </select>
                        </div>
                    </fieldset>

                    <fieldset className={styles.form__fieldset}>
                        <legend className={styles.form__legend}><span>3.</span>Verzorging</legend>

                        <div className={styles.form__input_group}>
                            <label className={styles.form__label} htmlFor="waterBehoefte">Behoefte aan water</label>
                            <span id="waterDesc" className={styles.form__label_description}>Vul hier de waterbehoefte van de plant in.</span>
                            <div className={styles.form__input_water_interval_group}>
                                <input type="text" id="waterBehoefte" className={styles.form__input_text} aria-describedby="waterDesc" placeholder="1" {...formik.getFieldProps('waterBehoefte')} />
                                <span>X per</span>
                                <select id="waterInterval" className={styles.form__input_select} {...formik.getFieldProps('waterInterval')}>
                                    <option value="">Standaard</option>
                                    <option value="perDag">Per dag</option>
                                    <option value="perWeek">Per week</option>
                                    <option value="perMaand">Per maand</option>
                                    <option value="perJaar">Per jaar</option>
                                </select>
                            </div>
                        </div>

                        <div className={styles.form__input_group}>
                            <label className={styles.form__label} htmlFor="voedingBehoefte">Behoefte aan voeding</label>
                            <span id="voedingDesc" className={styles.form__label_description}>Vul hier de behoefte aan voeding van de plant in.</span>
                            <input type="text" id="voedingBehoefte" className={styles.form__input_text} aria-describedby="voedingDesc" placeholder="Om de twee maanden, plantvoeding." {...formik.getFieldProps('voedingBehoefte')} />
                        </div>
                    </fieldset>

                    <fieldset className={styles.form__fieldset}>
                        <legend className={styles.form__legend}><span>4.</span>Giftig</legend>

                        <div className={styles.form__input_group}>
                            <label className={styles.form__label}>Is deze plant giftig?</label>
                            <span id="giftigDesc" className={styles.form__label_description}>Vink aan als deze plant giftig is.</span>

                            <div className={styles.form__input_checkbox_wrapper}>
                                <input type="checkbox" className={styles.form__input_checkbox} id="giftigCheckbox" aria-describedby="giftigDesc" {...formik.getFieldProps('giftigCheckbox')} />
                                <label className={styles.form__input_checkbox_label} htmlFor="giftigCheckbox">Ja, deze plant is giftig.</label>
                            </div>

                            <div className={styles.form__input_sub_group}>
                                <label className={styles.form__label} htmlFor="giftigAddon">Aanvulling</label>
                                <span id="giftigAddonDesc" className={styles.form__label_description}>Aanvullende beschrijving.</span>
                                <input type="text" id="giftigAddon" className={styles.form__input_text} aria-describedby="giftigAddon" placeholder="Deze plant kan giftig zijn voor ..." {...formik.getFieldProps('giftigAddon')} />
                            </div>

                        </div>
                    </fieldset>

                    <button type="submit" className={styles.form__submit_button} disabled={!formik.isValid}>Volgende stap</button>
                </form>

            </section>


        </main >
    );
};

export default Form;
```

<br>

Elk component heeft een eigen SCSS- module, waarin de styling voor dat specifieke component is gedefinieerd. Volgens de BEM notatie die Stefan in alle voorgaande componenten heeft gehanteerd, ben ik aan de slag gegaan met het opmaken van de geschreven HTML in het formuliercomponent.

<br>
<br>