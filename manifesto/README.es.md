[English](README.en.md) · [Italiano](README.it.md) · [Français](README.fr.md) · **Español** · [Deutsch](README.de.md) · [Română](README.ro.md) · [Polski](README.pl.md)

> **Estado de la traducción:** traducción completa de la v0.2; se solicita revisión técnica por una persona nativa. El [texto italiano](README.it.md) es la referencia mientras esté pendiente.

# R.AI.O.D.
**Research AI Open Source Developers**  
*Inteligencia distribuida · Conocimiento compartido · Código abierto*

## Manifiesto y hoja de ruta preliminar — v0.2

### La visión
R.AI.O.D. propone una iniciativa comunitaria abierta y sin ánimo de lucro para estudiar si puede construirse una infraestructura de IA distribuida con recursos informáticos ya existentes. Ordenadores sin utilizar, estaciones de trabajo, pequeños servidores y dispositivos heterogéneos podrían contribuir voluntariamente, conservando el control local de recursos y datos.

El objetivo no es imitar un centro de datos comercial ni prometer una «IA global», sino probar mediante experimentos reproducibles una arquitectura basada en computación distribuida, conocimiento compartido y, solo cuando resulte sostenible, aprendizaje cooperativo. Hipótesis, prototipos y resultados verificados deben distinguirse. Seguridad, privacidad, energía, gobernanza y utilidad deben medirse.

### Estrategia C — desarrollo paralelo mínimo
La v0.2 desarrolla conjuntamente dos componentes inseparables:

1. Un **worker mínimo** que ejecuta solo trabajos acotados, declarados y reproducibles, con consentimiento revocable, control local y límites explícitos de CPU, memoria, almacenamiento, red y tiempo.
2. Un **registro verificable de trabajos** que guarda identidad, especificación, entradas, versión del software, asignación, estado, salidas, pruebas de verificación y tiempos, sin datos personales innecesarios.

Sin registro, los resultados del worker serían difíciles de auditar; sin worker, el registro sería teórico. Desarrollarlos juntos permite probar pronto fiabilidad, procedencia y reproducibilidad. Un coordinador ligero puede asignar trabajos, pero no debe poseer datos locales ni convertirse en un punto de confianza no documentado.

### Primer experimento verificable
El primer objetivo no es ejecutar ni entrenar grandes modelos. Es demostrar que unos pocos nodos heterogéneos pueden completar un trabajo inocuo e independiente, detenerse y reanudarse, producir salidas identificables y permitir verificación independiente. Deben registrarse especificación, hashes de artefactos, versiones y resultado de verificación. Los registros deben minimizarse y no contener secretos ni datos personales.

## Hoja de ruta

### Fase 0 — Interés y censo voluntarios
- Publicar el manifiesto y recoger expresiones de interés no vinculantes.
- Censar anónima o seudónimamente hardware, capacidades, conectividad, disponibilidad y energía.
- Definir métricas, modelo de amenazas, reglas iniciales de gobernanza y criterios de parada.

**Resultado esperado:** panorama realista de recursos y protocolo experimental revisable.

### Fase 1 — Worker mínimo y registro verificable
- Especificar protocolo, formato de trabajos y estados del registro.
- Construir worker y coordinador experimentales con aislamiento y límites.
- Gestionar interrupciones, duplicación controlada, nodos desconectados y resultados inválidos.
- Verificar salidas independientemente y medir rendimiento, red y energía.

**Resultado esperado:** prueba reproducible de colaboración controlable entre pocos ordenadores.

### Fase 2 — Red distribuida voluntaria
- Admitir nodos remotos de forma controlada con comunicaciones autenticadas y cifradas.
- Planificar según capacidad, disponibilidad y preferencias locales.
- Aplicar sandbox, actualizaciones verificables, revocación y respuesta a incidentes.
- Estudiar nodos no fiables, resultados falsos e interrupciones.

**Resultado esperado:** red experimental con participantes intermitentes sin sacrificar control local ni verificabilidad.

### Fase 3 — Memoria y conocimiento cooperativos
- Mantener la memoria local y compartir conocimiento solo explícita y voluntariamente.
- Registrar procedencia, consentimiento, versiones, pruebas y condiciones de reutilización.
- Validar y deduplicar aportaciones, permitiendo corrección o revocación cuando corresponda.
- Evaluar la integración con modelos y herramientas de IA abiertos.

**Resultado esperado:** base de conocimiento cooperativa sin centralizar automáticamente datos privados.

### Fase 4 — Investigación sobre aprendizaje distribuido
- Evaluar aprendizaje federado y técnicas compatibles con el hardware disponible.
- Estudiar agregación, sincronización, ataques, privacidad y protección de aportaciones.
- Comparar beneficios medidos con costes energéticos, computacionales y de red.

**Resultado esperado:** evidencia experimental sobre formas útiles y sostenibles de aprendizaje cooperativo.

Completar una fase no garantiza la viabilidad de la siguiente. Cada fase puede terminar con un resultado negativo documentado.

## Requisitos orientativos del worker inicial

| Recurso | Mínimo experimental | Recomendado |
|---|---|---|
| CPU | x86-64 o ARM64, 2 núcleos | 4+ núcleos |
| RAM | 2 GB | 8 GB o más |
| Espacio libre | 5 GB | 20 GB o más |
| Sistema | Linux de 64 bits | Linux actualizado |
| Red | conexión de salida | conexión estable |
| GPU | no necesaria | opcional |
| Disponibilidad | ocasional | algunas horas al día |

Estos umbrales son para trabajos iniciales ligeros e independientes, no para grandes modelos lingüísticos. Las pruebas podrán cambiarlos; también puede declararse hardware inferior para futuras funciones de apoyo.

## Principios fundamentales
1. Participación libre, informada y revocable.
2. Código, protocolos y decisiones documentados abiertamente; licencias explícitas aún por elegir.
3. Propiedad y control local de los recursos.
4. Minimización de datos y ninguna recopilación automática de datos personales.
5. Seguridad desde el diseño, aislamiento, procedencia y verificación independiente.
6. Reutilización de hardware solo cuando tenga sentido técnico y energético.
7. Documentación pública, métricas legibles y procedimientos reproducibles.
8. Ninguna dependencia obligatoria de un único proveedor comercial de IA.
9. Gobernanza transparente, impugnable y resistente a la concentración de poder.
10. Ningún resultado o beneficio alegado sin pruebas proporcionales.

## Invitación
Buscamos personas interesadas en investigación, desarrollo, seguridad, traducción, gobernanza, experimentación y evaluación crítica. En esta fase no se solicitan inversiones, donaciones de hardware ni instalaciones.

**¿Cuántos recursos y capacidades podríamos reunir voluntariamente para comprobar esta idea?**

*R.AI.O.D. — De la potencia informática sin usar a la inteligencia compartida.*
