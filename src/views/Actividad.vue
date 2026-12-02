<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: ActividadController(:cuestionario="cuestionario") 
      // Para parrafo usar: ActividadController(:parrafo="parrafo")
      ActividadController(:cuestionario="cuestionario")
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    cuestionario: {
      tema: 'Nombre del CF',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar la comprensión de la estructura de una campaña publicitaria, sus componentes, los objetivos de comunicación, las estrategias y los modelos de campaña 360° y 4D.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!',
      titulo_reprobado: 'VUELVA A INTENTARLO',
      preguntas: [
        {
          id: 1,
          texto: '¿Cuál es la finalidad general de una campaña publicitaria?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Coordinar acciones de comunicación entre anunciante y consumidor.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Definir solamente los costos de fabricación del producto.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Sustituir la investigación por decisiones improvisadas.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Limitar la comunicación a la identidad gráfica.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 2,
          texto:
            '¿Qué conjunto reúne los tres elementos clave para desarrollar una campaña publicitaria?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Precio, inventario y distribución.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Investigación, *brief* e identidad corporativa.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Contabilidad, logística y contratación.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Producción, facturación y posventa.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 3,
          texto:
            'Una agencia recibe una solicitud de campaña sin objetivos de comunicación definidos. ¿Qué debe precisar primero en el *brief*?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La cantidad de empleados de otras empresas.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Los colores favoritos del equipo creativo.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Qué se busca comunicar y lograr con el mensaje.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'La fecha de renovación de los equipos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 4,
          texto:
            '¿Por qué es importante describir detalladamente el producto antes de formular la campaña?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Porque reemplaza el análisis del consumidor.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Porque permite omitir el estudio de la competencia.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Porque establece por sí sola la inversión en medios.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Porque aporta atributos y datos útiles para construir el mensaje.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 5,
          texto:
            'Una marca comercializa un mismo producto en diferentes tamaños y empaques. ¿Qué aspecto debe analizarse?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La línea de productos y sus presentaciones.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Solamente el organigrama administrativo.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'La frecuencia de pago de los proveedores.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'El número de sucursales de la agencia.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 6,
          texto:
            '¿Qué información es prioritaria para definir el mercado objetivo?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Los gustos personales de los diseñadores.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Las características demográficas y psicográficas del consumidor.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'La antigüedad de la maquinaria de la empresa.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Las preferencias exclusivas del anunciante.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 7,
          texto:
            '¿Para qué se consulta el manual de identidad corporativa al diseñar piezas publicitarias?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Para calcular las ventas sin indicadores.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Para sustituir el objetivo de la campaña.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Para mantener criterios coherentes de uso de marca.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Para elegir canales sin analizar el público.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 8,
          texto:
            'Una marca desea comunicar cercanía y confianza en sus anuncios. ¿Qué elemento orienta ese tono?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La cantidad de equipos de oficina.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'La ubicación del archivo documental.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'El costo de los materiales impresos.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'La personalidad de marca y su relación con el público.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 9,
          texto:
            '¿Cuál de los siguientes propósitos corresponde a un objetivo de conocimiento?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Dar a conocer los beneficios de un producto nuevo.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Lograr una compra inmediata mediante una promoción.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Modificar el hábito de consumo del comprador.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Incrementar el número de visitas a un establecimiento.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 10,
          texto:
            'Una campaña busca cambiar la percepción negativa de una marca. ¿Qué tipo de objetivo predomina?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Objetivo de medios cuantitativo.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Objetivo enfocado en la actitud.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Objetivo de distribución del producto.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Objetivo de control presupuestal.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 11,
          texto:
            '¿Qué objetivo se relaciona con inducir una prueba o compra del producto?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Objetivo de conocimiento institucional.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Objetivo de identidad corporativa.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Objetivo enfocado en el comportamiento.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Objetivo de descripción del servicio.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 12,
          texto:
            'Una campaña establece cuántas personas espera alcanzar con sus anuncios. ¿Qué variable de medios define?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Personalidad.', esCorrecta: false },
            { id: 'b', texto: 'Posicionamiento.', esCorrecta: false },
            { id: 'c', texto: 'Portafolio.', esCorrecta: false },
            { id: 'd', texto: 'Alcance.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 13,
          texto: '¿Qué indica la frecuencia dentro de los objetivos de medios?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'La cantidad de veces que el mensaje impactará al público en un periodo.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'La cantidad de referencias que ofrece la empresa.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'El número de competidores presentes en el mercado.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'La duración del proceso de fabricación.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 14,
          texto:
            '¿Qué relación debe considerarse entre intensidad y frecuencia en una campaña?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Ambas sustituyen el estudio del consumidor.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Su combinación influye en el impacto de la comunicación.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Se refieren únicamente al tamaño de las piezas.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Son independientes de la planeación de medios.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 15,
          texto:
            '¿Cuál de estas formulaciones presenta un objetivo de comunicación con medida y plazo?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Mejorar mucho la presencia de la marca.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Realizar publicidad en diferentes momentos.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Aumentar un 15% el conocimiento de marca en tres meses.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Conseguir que todas las personas prefieran el producto.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 16,
          texto:
            'Una empresa propone un objetivo imposible con los recursos disponibles. ¿Qué característica incumple?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Que sea flexible frente a cambios.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Que especifique la intención comunicativa.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Que se relacione con el mercado objetivo.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Que sea asumible en presupuesto y posibilidad de logro.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 17,
          texto:
            '¿Qué función cumplen las estrategias de comunicación en la estructura de campaña?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Trazar el camino para cumplir los objetivos definidos.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Eliminar la necesidad de establecer un mensaje.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Limitar las decisiones a la selección del logotipo.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Reemplazar el conocimiento del mercado objetivo.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 18,
          texto: '¿Qué caracteriza al modelo de campaña 360°?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Utilizar un único medio para mantener el mensaje.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Articular distintos canales para llegar al público objetivo.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Dirigir la comunicación solo a clientes internos.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Desarrollar piezas sin considerar la audiencia.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 19,
          texto:
            '¿Qué información resulta decisiva para seleccionar canales en una campaña 360°?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La distribución de espacios de la oficina.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'La disponibilidad de mobiliario de la agencia.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Las preferencias de comunicación del consumidor.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Los intereses personales del equipo financiero.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
        {
          id: 20,
          texto:
            'Según el componente, ¿qué caracteriza al modelo de campaña 4D?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Se limita a anuncios impresos de corta duración.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Evita la interacción con los consumidores.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Excluye la combinación de diversos medios.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Se proyecta a largo plazo según el ciclo de vida del consumidor.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los fundamentos de la estructura y planificación de una campaña publicitaria.',
          mensaje_incorrecto:
            'Se recomienda repasar la estructura, los objetivos y los modelos de campaña publicitaria para fortalecer su comprensión.',
        },
      ],
      mensaje_final_aprobado:
        'Ha alcanzado al menos el 70 % de respuestas correctas y demuestra comprensión de la estructura, los objetivos y los modelos de campaña publicitaria. Continúe aplicando estos conocimientos en la planeación de estrategias de comunicación.',
      mensaje_final_reprobado:
        'Aún no ha alcanzado el 70 % de respuestas correctas. Revise los contenidos sobre brief, mercado objetivo, identidad corporativa, objetivos y modelos de campaña; después, realice nuevamente el cuestionario.',
    },
  }),
}
</script>
