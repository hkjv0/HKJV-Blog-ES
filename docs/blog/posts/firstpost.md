---
date:
  created:  2026-10-02
  updated: 2026-11-27
categories:
  - Navegadores
---

# ¿Es realmente mejor un navegador basado en Chromium que uno basado en Firefox-Gecko?

Por lo general, cuando las personas comienzan a interesarse por la privacidad digital, el primer ámbito en el que ven la oportunidad de tomar medidas significativas es el navegador que utilizan (lo cual es correcto), pero la primera opción que suele venirles a la mente es Firefox o un navegador basado en él, lo cual no necesariamente garantiza una mayor seguridad y privacidad.

**¿Por qué la gente está cambiando de los navegadores basados en Chrome o Chromium a uno basado en Firefox?**

Para entender esto, primero hay que tener en cuenta que Chrome lo desarrolla Google, como mucha gente sabe. Por eso, cuando se enteran de los problemas de privacidad digital, muchas personas demonizan a Google (¡y tienen toda la razón al hacerlo!), pero se olvidan de que Google es una de las empresas que más apoya el código abierto; curioso, ¿no? Pero ese es un tema para otra publicación.

Por eso, por lo general, cuando la gente ve que Chrome/Chromium es "propiedad de Google", inmediatamente asumen que eso lo convierte en un navegador muy invasivo (tienen algo de razón, pero no del todo), así que deciden cambiarse a Firefox, donde el argumento principal es que es de "código abierto" e independiente (…aunque Google representa alrededor del 85 % de los ingresos de Mozilla Corporation, lo que le da una influencia financiera considerable sobre el desarrollo de Firefox). Lo interesante es que los navegadores más seguros de la actualidad como Vanadium (del proyecto Graphene OS), Trivalent (inspirado en Vanadium de Graphene OS y el navegador predeterminado de Secureblue) y, por supuesto, Chrome, están todos basados en Chromium, lo que te hace preguntarte: "¿Por qué?". Bueno, prepárate una taza de café, ¡vamos a empezar!

   1. **Aislamiento en entorno de prueba (sandboxing):** El aislamiento en entorno de prueba es actualmente uno de los pilares de la seguridad de los navegadores, y la implementación de Chromium es, en general, más madura y detallada que la de Firefox. En Android, en particular, el aislamiento de procesos y el aislamiento en entorno de prueba de Firefox son significativamente más débiles que los de Chromium, el cual aprovecha la función `isolatedProcess` a nivel del sistema operativo de Android para aislar el contenido web de manera más estricta.

   1. **Los "forks" de Firefox:** (como Librewolf) suelen empeorar la situación porque dependen de un grupo independiente de desarrolladores (lo cual no es necesariamente algo malo, pero es algo que hay que tener en cuenta) y porque el ciclo de actualizaciones puede ser un poco más lento, lo cual representa un problema en términos de seguridad (y, por lo tanto, de privacidad).

   1. **Extensiones:** Uno de los principales atractivos de Firefox (e incluso se utiliza como "publicidad" en las cuentas de redes sociales de Firefox) es que sigue siendo compatible con uBlock Origin, ya que Chrome (y ahora Edge) impusieron el uso de Manifest v3 al desactivar la compatibilidad con MV2, lo que ha dejado inútiles extensiones como uBlock Origin en esos navegadores; aunque en teoría esto pueda parecer un ataque a la privacidad, la realidad es que las extensiones aumentan de manera inherente la superficie de ataque y la huella digital, y uno de los principales objetivos era impedir la ejecución de código arbitrario, junto con otras preocupaciones importantes de seguridad, lo cual representó un gran paso adelante, pero no la solución definitiva.

También hay razones más técnicas, que se analizan con mayor detalle en los siguientes enlaces: [Guía de refuerzo de seguridad de RKNF](https://rknf404.github.io/chromium-hardening-guide/BROWSER_SELECTION/) y [Publicación de Madaidans sobre vulnerabilidades en Firefox y Chromium](https://madaidans-insecurities.github.io/firefox-chromium.html#)

Conclusión: Aunque Firefox resulta más atractivo desde el punto de vista filosófico, los datos reales muestran que los navegadores basados en Chromium, como Vanadium, Trivalent y Chrome Hardened, superan con creces a los navegadores basados en Gecko. El tiempo dirá si eso cambia, pero por ahora, si buscas verdadera privacidad, personalmente te recomiendo uno de los navegadores que aparecen en la guía de RKNF o simplemente usar Vanadium o Trivalent por tu cuenta. Espero que tengas un excelente día.
