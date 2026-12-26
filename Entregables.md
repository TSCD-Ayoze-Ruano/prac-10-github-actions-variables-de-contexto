# P10. GitHub Actions y variables de contexto

## Workflow de ejemplo

El archivo [contextos.yml](.github/workflows/contextos.yml) se ejecuta con cada `push`. El trabajo `comprobar` utiliza cuatro contextos.

| Contexto | Campo | Uso |
|---|---|---|
| `env` | `env.PRACTICA` | Recupera el identificador de la práctica definido en el workflow. |
| `github` | `github.event_name` | Identifica el evento que inició la ejecución. |
| `runner` | `runner.os` | Indica el sistema operativo de la máquina que ejecuta el trabajo. |
| `steps` | `steps.datos.outcome` | Permite mostrar la confirmación solo si el paso `datos` terminó con éxito. |

## Salidas anonimizadas de una ejecución real

![Registro de los dos pasos del trabajo comprobar](Desarrollo%20Prac%2010/images/image12.png)

En esta ejecución se obtuvieron las siguientes salidas:

```text
Práctica: P10
Evento: push
Sistema operativo: Linux
El paso anterior terminó correctamente
```

La última línea indica que se cumplió la condición `steps.datos.outcome == 'success'`.

Para consultar los registros originales en GitHub:

1. Abrir la pestaña **Actions** del repositorio y seleccionar **Práctica 10 - Contextos**.
2. Abrir una ejecución y seleccionar el trabajo (*job*) **comprobar**.
3. Desplegar los pasos (*steps*) **Mostrar datos de la ejecución** y **Comprobar el resultado del paso anterior** para consultar sus salidas.

Al compartir capturas del historial o de los registros, ocultar los nombres de cuenta, los identificadores y las rutas personales.

## Campos que deben excluirse de los registros

- **Credenciales.** Evitar imprimir `github.token`, `secrets.GITHUB_TOKEN` y cualquier otro valor de `secrets`. Quien tenga acceso al registro podría utilizar una credencial vigente con los permisos asociados.
- **Datos personales e identificadores.** Omitir campos como `github.actor`, `github.actor_id` y las direcciones de correo de los autores de los commits. Pueden identificar a personas y no son necesarios para comprobar el evento de inicio.
- **Contenido del evento.** Evitar volcar `github.event` completo. Según el evento, puede contener mensajes de commits, comentarios o descripciones con información privada. Para conocer el tipo de evento basta con consultar `github.event_name`.
- **Variables de entorno y rutas.** Evitar imprimir todas las variables con `printenv` o volcar el contexto `env` completo. Pueden incluir credenciales, direcciones internas o rutas con nombres de usuario.

En [R3.yml](.github/workflows/R3.yml) se aplicó este criterio seleccionando únicamente `github.event_name`, `runner.os`, `runner.arch` y `job.status`. Así se pudo identificar el evento, el entorno y el estado del trabajo sin volcar contextos completos.
