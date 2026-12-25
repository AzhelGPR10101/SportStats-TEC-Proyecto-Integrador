<div align="center">

# SportStats TEC

### Analítica Deportiva, Predicción y Eventos

**Tecnológico del Azuay** · Tecnología Superior en Desarrollo de Software · Ciclo 3

![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge)
![PyQt](https://img.shields.io/badge/PyQt-41CD52?style=for-the-badge)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge)

Fútbol · Indoor · Vóley

</div>

---

## Descripción

Sistema web y de escritorio con base de datos Oracle para gestionar los equipos y partidos del Tecnológico del Azuay, y estimar probabilidades de resultado mediante modelos estadísticos.

## Objetivos específicos

1. Diseñar la base de datos Oracle con transacciones, procedimientos, vistas de posiciones y un trigger que acumule sanciones.
2. Implementar en PyQt la administración y la mesa de control de los partidos.
3. Desarrollar la web con Angular y Spring Boot para consultar posiciones, sanciones y eventos.
4. Aplicar probabilidad, distribuciones y regresión, y comparar las estimaciones con los resultados reales.

## Funcionalidades planificadas

| Escritorio | Web | Estadística |
|---|---|---|
| Administración y catálogos | Posiciones y resultados | Probabilidades por deporte |
| Usuarios | Sanciones | Estimación de resultados |
| Mesa de control | Eventos deportivos y culturales | Comparación con resultados reales |

## Arquitectura

```mermaid
flowchart LR
    D[Escritorio<br>Python + PyQt] --> O[(Oracle)]
    W[Web<br>Angular] -->|API REST| S[Spring Boot]
    S --> O
    E[Estadística<br>Python] <--> O
```

> La integración del módulo estadístico está por definirse.

## Carrera beneficiada

<table align="center">
<tr><th>Entrenamiento Deportivo</th></tr>
<tr><td align="center">Podrá revisar el rendimiento de cada equipo</td></tr>
</table>

## Materias integradas

<table align="center">
<tr>
<td align="center"><b>POO II</b></td>
<td align="center"><b>Desarrollo Web</b></td>
<td align="center"><b>Base de Datos</b></td>
<td align="center"><b>Estadística</b></td>
<td align="center"><b>Expresión Oral<br>y Escrita</b></td>
</tr>
</table>

## Integrantes

<table align="center">
<tr>
<td align="center"><b>Santiago Brito</b></td>
<td align="center"><b>Adrián Pérez</b></td>
<td align="center"><b>Pablo Alvarado</b></td>
<td align="center"><b>Daniela Corte</b></td>
</tr>
</table>

## Cronograma (9 semanas · inicio 21/12/2026)

| Etapa | Semana | Estado |
|---|---|---|
| Requisitos y modelo entidad-relación | S1 | En curso |
| Modelo relacional, tablas y datos de prueba | S2 | Pendiente |
| Procedimientos, triggers, vistas y transacciones | S3 | Pendiente |
| Escritorio, API, web y estadística | Desde S4 | Pendiente |
| Integración, pruebas, correcciones y entrega | Hasta S9 | Pendiente |

## Estructura propuesta

```
SportStats-TEC/
├── database/     # Scripts SQL
├── desktop/      # Aplicación PyQt
├── backend/      # API Spring Boot
├── frontend/     # Aplicación Angular
├── statistics/   # Modelos estadísticos
└── docs/         # Documentación y manual
```

## Privacidad

Este repositorio no incluye credenciales, claves ni datos reales de estudiantes. Los datos de prueba son ficticios.
