# Ejercicio 1B: Publicar un sitio Jekyll en Amazon S3

Documentación de los pasos para construir un sitio con Jekyll y alojarlo como sitio web estático en un bucket de Amazon S3.

---

## 1. Preparar el sitio

### 1.1 Configurar `_config.yml`

Edita el archivo `_config.yml` y establece `baseurl` vacío y `url` con el endpoint del sitio web de S3:

```yaml
baseurl: ""
url: "http://iaw-actividad21-1b-moreno-jorge.s3-website-us-east-1.amazonaws.com"
```

### 1.2 Construir el sitio

```bash
bundle exec jekyll build
```

### 1.3 Comprobar los archivos generados

Verifica que existen `_site/index.html` y `_site/404.html`:

```bash
ls _site/index.html _site/404.html
```

---

## 2. Crear y configurar el bucket

### 2.1 Crear el bucket

Crea un bucket con un nombre único en la región de trabajo. El nombre debe seguir este formato:

```
iaw-actividad21-1b-moreno-jorge
```
![captura con el bucket ya creado](capt/capt1.png)
### 2.2 Desactivar el bloqueo de acceso público

En la pestaña **Permisos**:

1. Desactiva **Bloquear todo el acceso público**.
2. Confirma el aviso que aparece.
![captura con el accso publico desbloqueado ](capt/capt2.png)

### 2.3 Activar el alojamiento de sitios web estáticos

En **Propiedades → Alojamiento de sitios web estáticos**:

1. Actívalo.
2. Documento de índice: `index.html`
3. Documento de error: `404.html`
![captura activando el alojamineto ](capt/capt3.png)

### 2.4 Añadir la política del bucket

En **Permisos → Política del bucket**, pega la siguiente política cambiando el nombre del bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "LecturaPublica",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::iaw-actividad21-1b-moreno-jorge/*"
  }]
}
```
![captura con las politicas del bucket ](capt/capt4.png)
---

## 3. Primera subida: consola

1. Ve a **Objetos → Cargar**.
2. Arrastra **el contenido** de `_site` (no la carpeta en sí).
3. Abre el **punto de enlace del sitio web** que aparece en **Propiedades**.
4. Comprueba que funcionan:
   - La portada
   - Un post
   - Una página interna
   - Una URL inexistente (debe mostrar el error 404)

---

## 4. Segunda subida: AWS CLI (opcional)

Con la AWS CLI configurada (`aws configure`), sincroniza el contenido de `_site` con el bucket:

```bash
aws s3 sync _site/ s3://iaw-actividad21-1b-moreno-jorge --delete
```

Después, vuelve a abrir el punto de enlace del sitio web y repite las comprobaciones del apartado anterior.