### Uso de IA
Si la use, para preguntarle sobre todo el paso a paso que debía de seguir con respecto al enunciado, para aclarar dudas acerca de la estructura del proyecto, y de que criterios finales serian los que se iban a tomar en cuenta, tambien la use para preguntarle estructuras de texto, una idea visual de como deberia quedar estructurada cada pagina, sobre todo para texto y que por medio de una maqueta me ayude a entenderlo mejor.

## PROMPTS
1. Apartir de este momento, serás mi guía del paso a paso a seguir, con respecto a este enunciado. NO me des el codigo, funciona como profesor y guia, indicandome por pasos, lo que debo ir haciendo. Ten en cuenta que quiero trabajar bajo bootstrap, para agilizar un poco el proceso. Mi repositorio se llama ViceWaveStudio.
        >R// Leí el enunciado y lo usaré como guía del proyecto, distinguiendo sus requisitos de tus instrucciones: no te daré el código; te explicaré qué hacer, paso a paso, y tendremos en cuenta tu preferencia por Bootstrap. El PDF pide Tailwind CSS 4.1.18 por CDN, así que hay una diferencia que conviene resolver antes de maquetar. /home/jcamiloluna/Downloads/ViceWave_Studio_Enunciado.pdf

        >El enunciado especifica tres páginas —Inicio, Servicios y Contacto—, una entrega de cuatro horas y requisitos de diseño adaptable, accesibilidad, temas, Git, publicación y documentación. Propone una agenda, pero esa agenda es sugerida; Bootstrap es tu preferencia explícita. Como guía, te ayudaré a implementarlo con Bootstrap y a identificar qué requisitos del enunciado podrían verse afectados por esa elección. Si la evaluación exige cumplir el PDF literalmente, el punto de Bootstrap/Tailwind debe aclararse con quien evalúa.
        >Paso 1: confirmar el repositorio
        >Abre el repositorio ViceWaveStudio y comprueba que puedes verlo en el terminal o en tu editor. Antes de cambiar archivos, revisa qué contiene: no borres ni reemplaces nada que ya exista. Si el repositorio aún está vacío, el primer objetivo será preparar la estructura requerida:
        >- index.html
        >- servicios.html
        >- contacto.html
        >- css/site.css
        >- assets/
        >- README.md
        >- PROMPTS.md
        >- BITACORA.md
        >Cuando estés en el repositorio, dime qué archivos ves —o comparte una captura— y seguimos con el siguiente paso.

2. Como deberia de ir acomodada la información en mi index.html, muestrame unicamente visualmente que debe decir y mas o menos como se debe ver
        R//
┌─────────────────────────────────────────────────────────────────┐
│ VICEWAVE STUDIO          Inicio   Servicios   Contacto          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ESTRATEGIA + CREATIVIDAD                 ┌───────────────────┐ │
│                                           │                   │ │
│  Ideas que mueven                         │   FOTO PRINCIPAL  │ │
│  marcas junto al mar.                     │   hotel / playa   │ │
│                                           │                   │ │
│  Branding, experiencias digitales         └───────────────────┘ │
│  y campañas para hospitalidad y ocio.                           │
│                                                                 │
│  [Conoce los servicios]  [Hablemos de tu proyecto]              │
├─────────────────────────────────────────────────────────────────┤
│ LO QUE HACEMOS                                                  │
│                                                                 │
│ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────┐ │
│ │ Identidad    │ │ Experiencias │ │ Contenido y  │ │ Campañas │ │
│ │ de marca     │ │ digitales    │ │ fotografía   │ │ digitales│ │
│ │              │ │              │ │              │ │          │ │
│ │ Una marca    │ │ Webs pensadas│ │ Imágenes y   │ │ Ideas que│ │
│ │ con carácter │ │ para atraer  │ │ piezas que   │ │ conectan │ │
│ │ propio.      │ │ y convertir. │ │ cuentan tu   │ │ con tu   │ │
│ │              │ │              │ │ historia.    │ │ público. │ │
│ │ [Ver más]    │ │ [Ver más]    │ │ [Ver más]    │ │ [Ver más]│ │
│ └──────────────┘ └──────────────┘ └──────────────┘ └──────────┘ │
├─────────────────────────────────────────────────────────────────┤
│ PROYECTOS                                                       │
│ Una selección de ideas hechas para dejar huella.                │
│                                                                 │
│ ┌───────────────────────┐  ┌──────────────────────────────────┐ │
│ │                       │  │                                  │ │
│ │  FOTO DEL PROYECTO    │  │  FOTO DEL PROYECTO               │ │
│ │                       │  │                                  │ │
│ └───────────────────────┘  └──────────────────────────────────┘ │
│  CASA MAREA                 BRISA BEACH CLUB                    │
│  Identidad · Hospitalidad   Campaña · Gastronomía               │
│                                                                 │
│ ┌───────────────────────┐  ┌──────────────────────────────────┐ │
│ │                       │  │                                  │ │
│ │  FOTO DEL PROYECTO    │  │  FOTO DEL PROYECTO               │ │
│ │                       │  │                                  │ │
│ └───────────────────────┘  └──────────────────────────────────┘ │
│  HOTEL SALINA              FESTIVAL COSTA VIVA                  │
│  Web · Turismo             Contenido · Eventos                  │
├─────────────────────────────────────────────────────────────────┤
│ ¿Tienes un proyecto en mente?                                   │
│ Cuéntanos qué quieres crear.                                    │
│                                                                 │
│                   [Hablemos de tu proyecto]                     │
├────────────────────────────────────────────────────────────────-┤
│ VICEWAVE STUDIO            Inicio   Servicios   Contacto        │
│ Diseño para hospitalidad, gastronomía y experiencias en la costa│
└─────────────────────────────────────────────────────────────────┘

3. Segui preguntando sobre estructura, ahora en la parte de servicios.html y ayudas en documentación de bootstrap para tener una idea de como hacer ciertos section, como me lo estaba planteando la IA que debia de hacerlo, le pregunte si estaba bien hecho mi index, y que podia mejorar. 
        R//
┌────────────────────────────────────────────────────────────────────┐
│ VICEWAVE STUDIO                    Inicio   Servicios   Contacto   │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│ SERVICIOS                                                          │
│ Ideas y herramientas para marcas que viven experiencias.           │
│                                                                    │
│ ┌────────────────────────────┐  ┌────────────────────────────┐     │
│ │ 01 · IDENTIDAD DE MARCA    │  │ 02 · EXPERIENCIAS DIGITALES│     │
│ │                            │  │                            │     │
│ │ Construimos una identidad  │  │ Diseñamos sitios y         │     │
│ │ reconocible y coherente.   │  │ recorridos digitales       │     │
│ │                            │  │ claros y atractivos.       │     │
│ │ Incluye: estrategia,       │  │ Incluye: diseño web,       │     │
│ │ concepto y sistema visual. │  │ contenido y reservas.      │     │
│ │                            │  │                            │     │
│ │ [Hablemos de tu marca]     │  │ [Hablemos de tu proyecto]  │     │
│ └────────────────────────────┘  └────────────────────────────┘     │
│                                                                    │
│ ┌────────────────────────────┐  ┌────────────────────────────┐     │
│ │ 03 · CONTENIDO Y           │  │ 04 · CAMPAÑAS DIGITALES    │     │
│ │     FOTOGRAFÍA             │  │                            │     │
│ │ Creamos piezas visuales   │  │ Planeamos campañas que      │     │
│ │ que cuentan tu historia.  │  │ conectan con tu público.    │     │
│ │ Incluye: fotografía,       │  │ Incluye: concepto, piezas  │     │
│ │ video y contenido social. │  │ y estrategia de difusión.   │     │
│ │ [Hablemos de contenido]   │  │ [Hablemos de una campaña]   │     │
│ └────────────────────────────┘  └────────────────────────────┘     │
├────────────────────────────────────────────────────────────────────┤
│ NUESTRO PROCESO                                                    │
│                                                                    │
│  01                    02                    03                    │
│  Conversamos     →     Definimos       →     Creamos y entregamos  │
│  Entendemos tu        Acordamos el          Diseñamos, revisamos   │
│  marca y objetivos.   alcance y el plan.    y preparamos el cierre.│
├────────────────────────────────────────────────────────────────────┤
│ PREGUNTAS FRECUENTES                                               │
│                                                                    │
│ ▸ ¿Con qué tipo de marcas trabajan?                                │
│ ▸ ¿Puedo contratar un solo servicio?                               │
│ ▸ ¿Cuánto tarda un proyecto?                                       │
├────────────────────────────────────────────────────────────────────┤
│ ¿Listo para darle forma a tu proyecto?                             │
│ Cuéntanos qué necesitas y encontraremos el servicio adecuado.      │
│                         [Hablemos de tu proyecto]                  │
├────────────────────────────────────────────────────────────────────┤
│ VICEWAVE STUDIO                  Inicio   Servicios   Contacto     │
└────────────────────────────────────────────────────────────────────┘
            >Tu estructura de index.html está bien organizada: tiene navegación, un único título principal, secciones con encabezados y enlaces a las otras páginas
            Antes de seguir, revisa estos detalles:
                - Menú móvil:
                - Imágenes de proyectos y portada
                - Puntos de anclaje
                - Páginas y temas
                - Requisito de framework (el proyecto pide tailwind por CDN)

4. Segui preguntando acerca de la estructura de contacto, y le pedi que revisara mi servicios.html y me hicicera observaciones, revisa servicios.html dime si es funcional, y dime como seria la estructura para contacto.html por favor.
        R// 
┌─────────────────────────────────────────────────────────────────┐
│ VICEWAVE STUDIO          Inicio   Servicios   Contacto           │
├───────────────────────────────────────────────────────────────── ┤
│ CONTACTO                                                         │
│ Cuéntanos qué tienes en mente.                                   │
│                                                                  │
│ ┌──────────────────────┐  ┌────────────────────────────────────┐ │
│ │ HABLEMOS             │  │ ESCRÍBENOS                         │ │
│ │                      │  │                                    │ │
│ │ ¿Tienes un hotel,    │  │ Nombre                             │ │
│ │ restaurante, club o  │  │ [                                ] │ │
│ │ evento en mente?     │  │                                    │ │
│ │ Cuéntanos un poco y  │  │ Correo electrónico                 │ │
│ │ te responderemos.    │  │ [                                ] │ │
│ │                      │  │                                    │ │
│ │ Correo               │  │ Servicio que te interesa           │ │
│ │ hola@vicewave.studio │  │ [Selecciona un servicio            ▼]│ 
│ │                      │  │                                    │ │
│ │ Ubicación            │  │ Presupuesto aproximado             │ 
│ │ Costa Caribe, CO     │  │ [Selecciona un rango               ▼]│ 
│ └──────────────────────┘  │                                    │ │
│                            │ Cuéntanos sobre tu proyecto        │ │
│                            │ [                                ] │ │
│                            │ [                                ] │ │
│                            │                                    │ │
│                            │ □ Acepto que me contacten          │ │
│                            │                                    │ │
│                            │ [Enviar consulta]                  │ │
│                            └────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────────┤
│ PREGUNTAS FRECUENTES                                            │
│ ▸ ¿Qué información debo incluir?                                │
│ ▸ ¿Cuándo recibiré una respuesta?                               │
├─────────────────────────────────────────────────────────────────┤
│ VICEWAVE STUDIO          Inicio   Servicios   Contacto          │
└─────────────────────────────────────────────────────────────────┘



