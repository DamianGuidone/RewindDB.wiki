# Primeros pasos

Tu primera prueba, sin servidor y sin tocar ningún archivo: SQLite en memoria desde la GUI.

## 1. Arrancá la app

Desde el código (ver [[Instalación]] para el paquete instalable):

```bash
cd src/RewindDB.Web && npm ci && npm run build && cd ../..
dotnet build RewindDB.slnx
dotnet run --project src/RewindDB.Api
```

Abrí `http://localhost:5036/`. La ventana principal ya te explica el circuito: a la derecha está el panel **Trabajo** con una guía de un paso sobre el área vacía.

## 2. Primera prueba con SQLite en memoria

1. En el panel **Conexión** (a la izquierda), pulsá **SQLite en memoria**: configura `:memory:`, sin servidor ni contraseña. Es justo para aprender y para que un QA pruebe un conjunto de cambios sin tocar datos reales.
2. Escribí SQL en el **Borrador SQL** del editor, por ejemplo:

   ```sql
   SELECT 1;
   ```

3. Pulsá **Ejecutar prueba**: se abre una transacción de prueba y el panel **Prueba** (abajo) muestra las filas de cada consulta, con copiar TSV/CSV.
4. Al terminar, elegí **Confirmar** (queda) o **Descartar** (no pasa nada en la base). Si te olvidás, la prueba **expira sola** a los minutos y el servidor la revierte.

## 3. Probar archivos de verdad

1. En **Archivos locales**, elegí tu carpeta de scripts (Explorar o escribir la ruta → *Listar archivos*) y marcá los `.sql`.
2. En el panel **Trabajo**, confirmá la **Carpeta de scripts** y pulsá **Cargar archivos**: la lista aparece **en el orden en que se va a ejecutar**, agrupada por carpeta, con el estado del rollback de cada archivo.
3. Desmarcá lo que no va; reordená arrastrando ⠿ o con ↑/↓. El orden es tuyo y persiste.
4. Con la conexión elegida (SQLite en memoria sirve para practicar): **Analizar impacto** (sólo lectura) → **Aplicar plan…** (pide confirmación). Si algo falla, cada script tiene su salida: ver [[Conceptos]] § «Cómo volver atrás».

> Si un script no tiene su `*_VOLVER.sql`, el panel lo marca «sin rollback»: podés generarlo desde la definición vigente en la base (botón **Generar**, en la columna Rollback) y guardarlo recién después de revisarlo en la vista **Rollback** del editor.

## Siguiente

- El circuito completo, explicado: [[Conceptos]].
- Conectar a tu base real: [[Conexiones, perfiles y proyectos]].
- Todo lo que la ventana puede hacer: [[Guía de la GUI]].
