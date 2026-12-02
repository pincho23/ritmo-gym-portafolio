![Ritmo Gym](assets/cover.svg)

# Ritmo Gym

**Seguimiento de entrenamiento · Uso sin conexión · Caso de estudio**

Un diario de entrenamiento en español para registrar sesiones, revisar el historial y entender la evolución de las cargas.

[← Volver al perfil](https://github.com/pincho23) · [Otro proyecto: Finanzas en Pareja →](https://github.com/pincho23/finanzas-en-pareja-portafolio)

## El problema

Un registro de entrenamiento debe ser rápido en el gimnasio y útil después. La conectividad variable y el cambio entre dispositivos añaden dificultades para mantener un historial consistente.

## La propuesta

| Necesidad | Respuesta del producto |
| :--- | :--- |
| Registrar una sesión | Fecha, ejercicio, series, repeticiones, peso y notas. |
| Encontrar ejercicios | Catálogo de 67 opciones. |
| Entender la evolución | Panel con volumen por día, cargas máximas y contadores. |
| Revisar el historial | Filtros por ejercicio y periodos de tiempo. |
| Continuar sin conexión | Guardado local y sincronización al recuperar acceso. |
| Usar distintos dispositivos | Base para iOS, Android y web instalable. |

## Recorrido de uso

**Elegir ejercicio → Registrar series → Guardar sesión → Revisar progreso**

La aplicación prioriza la persistencia local y mantiene pendientes los cambios que todavía deben sincronizarse.

## Decisiones de producto

- **Continuidad de uso:** los registros se guardan primero en el dispositivo.
- **Separación de cuentas:** cada usuario conserva su espacio local y su copia sincronizada.
- **Historial consistente:** los reintentos y las eliminaciones se contemplan para evitar duplicados o la reaparición de registros borrados.
- **Métricas comprensibles:** el volumen y la carga máxima ayudan a explorar el entrenamiento registrado.

## Tecnologías

**Expo · React Native · TypeScript · Supabase · PWA**

## Alcance y estado

El proyecto documenta pruebas de cálculo, validación, persistencia, aislamiento local y sincronización. Estas pruebas no sustituyen las comprobaciones en dispositivos físicos ni la validación del control de acceso del servicio conectado.

La versión web requiere una primera carga con conexión para preparar el uso sin internet. El primer acceso y la renovación de una sesión caducada requieren conexión. La documentación no registra binarios firmados ni publicación en tiendas móviles.

## Sobre este repositorio

Este es un **repositorio de presentación**. Contiene exclusivamente este caso de estudio y su portada gráfica. No distribuye código de la aplicación, reglas internas de sincronización, credenciales ni registros personales de entrenamiento.

La portada es una pieza editorial del portafolio, no una captura de la aplicación. No hay una demo pública vinculada desde este repositorio.
