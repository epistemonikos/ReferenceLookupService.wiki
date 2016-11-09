**Búsqueda Integrada (CrossRef + Mendeley)**
----

Busca una referencia bibliográfica en CrossRef y Mendeley, y retorna aquella que sea la más "correcta".

* **URL**

  /api/v1/search

* **Método:**
  `GET` | `POST`
  
*  **Parámetros URL**

   **Obligatorios:**
 
   `ref=[string]` La referencia a buscar.

   **Opcionales:**
 
   `get_all=[boolean]` Retorna TODOS los resultados, sin filtrar.
   `get_both`=[boolean]` Retorna el mejor resultado de cada uno de los servicios consultados.

* **Respuesta Exitosa:**

En caso de éxito, el servidor retornará un código 200 y un JSON con el número de resultados y los resultados.

  * **Code:** 200 <br />
    **Content:** 
    ```
    {
        length: 1,
        result: [
        {
        abstract: "The purpose of this study was to investigate the effects of whole-body cryotherapy (WBC) on proprioceptive function, muscle force recovery following eccentric muscle contractions and tympanic temperature (TTY). Thirty-six subjects were randomly assigned to a group receiving two 3-min treatments of −110 ± 3 °C or 15 ± 3 °C. Knee joint position sense (JPS), maximal voluntary isometric contraction (MVIC) of the knee extensors, force proprioception and TTY were recorded before, immediately after the exposure and again 15 min later. A convenience sample of 18 subjects also underwent an eccentric exercise protocol on their contralateral left leg 24 h before exposure. MVIC (left knee), peak power output (PPO) during a repeated sprint on a cycle ergometer and muscles soreness were measured pre-, 24, 48 and 72 h post-treatment. WBC reduced TTY, by 0.3 °C, when compared with the control group (P<0.001). However, JPS, MVIC or force proprioception was not affected. Similarly, WBC did not effect MVIC, PPO or muscle soreness following eccentric exercise. WBC, administered 24 h after eccentric exercise, is ineffective in alleviating muscle soreness or enhancing muscle force recovery. The results of this study also indicate no increased risk of proprioceptive-related injury following WBC.",
        authors: [
{
given: "J. T.",
family: "Costello"
},
{
given: "L. A.",
family: "Algar"
},
{
given: "A. E.",
family: "Donnelly"
}
],
language: null,
type: "journal",
rating: {
authors: 0,
year: 1,
title: 0.8333333333333334,
total: 0.6416666666666667
},
publication_type: {
issn: "09057188",
title: "Scandinavian Journal of Medicine and Science in Sports",
pagination: null,
year: 2012,
cited_medium: null,
volume: null,
issue: null
},
source: "Mendeley",
title: "Effects of whole-body cryotherapy (-110??C) on proprioception and indices of muscle damage",
ids: {
pubmed: "21477164",
embase: null,
doi: "10.1111/j.1600-0838.2011.01292.x",
scopus: "2-s2.0-84858277953"
}
}
]
}
    ``` 
* **Error Response:**

  <_Most endpoints will have many ways they can fail. From unauthorized access, to wrongful parameters etc. All of those should be liste d here. It might seem repetitive, but it helps prevent assumptions from being made where they should be._>

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 