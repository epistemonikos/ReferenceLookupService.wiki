Busca una referencia bibliográfica en Mendeley, y retorna el resultado más "correcto".

###URL

`/api/v1/mdsearch`

###Métodos:
`GET` | `POST`

###Parámetros URL

####Obligatorios:

* `ref=[string]` La referencia a buscar.

###Solicitud Exitosa

En caso de éxito, el servidor retornará un código 200 y un JSON con el número de resultados y los resultados en el formato "estándar" de la API.

**Código:** 200 <br />
**Contenido:**

```json
{
    "length": 1,
    "result": [
        {
            "abstract": "...",
            "authors": [{ ... }],
            ...
        }
    ]
}

```
###Solicitud Fallida

En caso de no incluir un parámetro obligatorio, el servidor responde con un mensaje de error:

**Código:** 400 BAD REQUEST <br />
**Contenido:** `{"message": {"ref": "Missing required parameter in the post body or the query string"}}`


En caso de que la búsqueda sea infructuosa, retorna 404:

**Código:** 404 NOT FOUND <br />
**Contenido:** `{ "message": "No results found for query <query>."}`

###Ejemplo

Solicitud:
```bash
$ curl "http://0.0.0.0:5001/api/v1/mdsearch?ref=rada%20gabriel"
```

Respuesta:
```json
{
    "length": 1,
    "result": [
        {
            "abstract": "BACKGROUND: Hot flushes are common in women with a history of breast cancer. Hormonal therapies are known to reduce these symptoms but are not recommended in women with a history of breast cancer due to their potential adverse effects. The efficacy of non-hormonal therapies is still uncertain. OBJECTIVES: To assess the efficacy of non-hormonal therapies in reducing hot flushes in women with a history of breast cancer. SEARCH STRATEGY: We searched the Cochrane Breast Cancer Group Specialised Register, CENTRAL (The Cochrane Library), MEDLINE, EMBASE, LILACS, CINAHL, PsycINFO (August 2008) and WHO ICTRP Search Portal. We handsearched reference lists of reviews and included articles, reviewed conference proceedings and contacted experts. SELECTION CRITERIA: Randomized controlled trials (RCTs) comparing non-hormonal therapies with placebo or no therapy for reducing hot flushes in women with a history of breast cancer. DATA COLLECTION AND ANALYSIS: Two authors independently selected potentially relevant studies, decided upon their inclusion and extracted data on participant characteristics, interventions, outcomes and the risk of bias of included studies. MAIN RESULTS: Sixteen RCTs met our inclusion criteria. We included six studies on selective serotonin (SSRI) and serotonin-norepinephrine (SNRI) reuptake inhibitors, two on clonidine, one on gabapentin, two each on relaxation therapy and homeopathy, and one each on vitamin E, magnetic devices and acupuncture. The risk of bias of most studies was rated as low or moderate. Data on continuous outcomes were presented inconsistently among studies, which precluded the possibility of pooling the results. Three pharmacological treatments (SSRIs and SNRIs, clonidine and gabapentin) reduced the number and severity of hot flushes. One study assessing vitamin E did not show any beneficial effect. One of two studies on relaxation therapy showed a significant benefit. None of the other non-pharmacological therapies had a significant benefit. Side-effects were inconsistently reported. AUTHORS' CONCLUSIONS: Clonidine, SSRIs and SNRIs, gabapentin and relaxation therapy showed a mild to moderate effect on reducing hot flushes in women with a history of breast cancer. NON-HORMONAL INTERVENTIONS FOR REDUCING HOT FLUSHES IN WOMEN WITH A HISTORY OF BREAST CANCER: Breast cancer is one of the most frequent cancers worldwide and its treatment can produce disturbing symptoms including hot flushes, the sudden feeling of heat in the face, neck and chest. Hormonal treatments are used to control such symptoms in postmenopausal women but for women with a history of breast cancer these are not recommended as they can induce cancer growth. The aim of this review is to evaluate the efficacy of non-hormonal interventions in treating hot flushes in such women. We found 10 randomised controlled studies assessing pharmacological therapies and six assessing non-pharmacological treatments (complementary or alternative therapies). The 10 studies on pharmacological therapies included two on clonidine (an antihypertensive that stimulates a norepinephrine receptor implicated in the initiation of flushes), one on gabapentin (an anticonvulsant that diminishes hot flushes through an unknown mechanism), six on selective serotonin or serotonin-norepinephrine reuptake inhibitors (antidepressants that increase the levels of serotonin and norepinephrine, both implicated in the generation of hot flushes) particularly venlafaxine, paroxetine, sertraline and fluoxetine, and one on vitamin E (mechanism unknown).Clonidine, antidepressants and gabapentin reduced the number and severity of hot flushes. Vitamin E did not reduce the number or severity of hot flushes.Of the six studies evaluating non-pharmacological therapies, two were on homeopathy (one evaluated a single homeopathic remedy in a group and the Hyland's menopause formula in a second group; and the other study evaluated homeopathic medicines in tablet, granule or liquid form, prepared by a single pharmacy), two on relaxation therapy (occupational therapist-guided relaxation consisting in stress management, written information about stress, deep breathing techniques, muscle relaxation and guided imagery), one on acupuncture (eight treatment sessions, 19 acupuncture points) and one on magnetic therapy (magnetic devices attached to participants' skin, placed over acupuncture or acupressure sites).In the studies on non-pharmacological therapies, relaxation therapy was the only one that probably reduced the frequency and severity of hot flushes. Homeopathy, acupuncture and magnetic therapy may not lead to any differences in the number and severity of hot flushes.One limitation of our review is that it is not possible to say if some treatments are better than others. Another limitation is that adverse effects were not clearly reported in all studies.",
            "authors": [
                {
                    "family": "Gabriel",
                    "given": "Rada"
                },
                {
                    "family": "Daniel",
                    "given": "Capurro"
                },
                {
                    "family": "Tomas",
                    "given": "Pantoja"
                },
                {
                    "family": "Javiera",
                    "given": "Corbal\u00e1n"
                },
                {
                    "family": "Gladys",
                    "given": "Moreno"
                },
                {
                    "family": "M",
                    "given": "Letelier Luz"
                },
                {
                    "family": "Claudio",
                    "given": "Vera"
                }
            ],
            "ids": {
                "doi": "10.1002/14651858.CD004923.pub2",
                "embase": null,
                "pubmed": "20824841",
                "scopus": null
            },
            "language": null,
            "publication_type": {
                "cited_medium": null,
                "issn": null,
                "issue": null,
                "pagination": null,
                "title": "Rada Gabriel, Capurro Daniel, Pantoja Tomas, Corbal\u00e1n Javiera, Moreno Gladys, Letelier Luz M, Vera Claudio. Non-hormonal interventions for hot flushes in women with a history of breast cancer. Cochrane Database of Systematic Reviews: Reviews 2010 Issue 9 ",
                "volume": null,
                "year": 2010
            },
            "rating": {
                "authors": 0.07142857142857142,
                "title": 0.07692307692307693,
                "total": 0.06785714285714287,
                "year": 0
            },
            "source": "Mendeley",
            "title": "Non-hormonal interventions for hot flushes in women with a history of breast cancer",
            "type": "book_section"
        }
    ]
}

```

###Notas

El servicio puede retornar más mensajes de error que los detallados, sin embargo éstos sólo aparecerán en el caso de que fallen ambos servicios remotos.
