# Introducción a Camunda 8 — Coomeva Corporativo

**Presenta:** Juan Sebastian Gonzalez Camacho — Solution Architect Jr (VortexBird)
**Audiencia:** equipo técnico de Coomeva Corporativo
**Duración:** ~20 min (16 diapositivas)
**Nivel:** intermedio (arquitectura + BPMN + componentes)
**Marca:** VortexBird (navy #001D3B · teal #00A7B2 · orange #F79333)

## Sistema de diseño
- Fondos reutilizados del PDF: `bg-title.png` (navy, logo arriba-izq) y `bg-content.png` (blanco + pie navy con www.vortexbird.com).
- Tipografía: Space Grotesk (títulos) · Manrope (cuerpo) · JetBrains Mono (etiquetas técnicas).
- Layouts paralelos: kicker mono naranja + título · slides oscuras solo para portada/demo/cierre.

## Secuencia de títulos (estilo: frase nominal corta de manual)
1. Portada — Introducción a Camunda 8
2. Agenda
3. Orquestación de procesos: ¿qué es BPM?
4. El cambio de paradigma: Camunda 7 vs Camunda 8
5. Arquitectura de Camunda 8
6. Zeebe: el motor distribuido
7. La suite: Operate, Tasklist, Optimize, Connectors
8. BPMN 2.0: modelar el flujo
9. DMN: las reglas como tablas de decisión
10. Job Workers: orquestar tu código
11. Despliegue: SaaS vs Self-Managed
12. Seguridad y escalabilidad
13. Casos de uso para Coomeva
14. Caso práctico: Seguros VidaSegura (diagrama BPMN + DMN)
15. Demo en vivo
16. Cierre y preguntas

## Caso demo (VidaSegura)
Evaluación de solicitud de seguro de vida dividida en dos pilares independientes:
Start → Gateway paralelo → [Riesgo Médico (DMN)] + [Viabilidad Financiera (DMN)]
→ Join → Veredicto Final (DMN cruza ambos) → End.
Demo en vivo: modelar en Camunda Modeler → desplegar → iniciar desde Tasklist → ver instancias en Operate.
