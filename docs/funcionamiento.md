# Funcionamiento de vapor-algebra

Qué ocurre desde que se despliega el proyecto en Railway hasta que abres `https://zplot.com` en el navegador y navegas por la web.

Cada bloque de código indica el fichero y las líneas donde se encuentra. Las rutas son relativas a la raíz del repositorio.

---

## Fase 0: el despliegue (pasa una vez, en cada push a `main`)

Railway detecta el push en GitHub y construye la imagen con el `Dockerfile`, en dos etapas.

**Etapa `build`:** usa una imagen con el compilador de Swift.

[`Dockerfile:4`](../Dockerfile#L4)
```dockerfile
FROM swift:6.3-noble AS build
```

Primero resuelve las dependencias (Vapor, Leaf, AlgebraPackage…). Esta capa se guarda en caché mientras `Package.swift` y `Package.resolved` no cambien:

[`Dockerfile:19-21`](../Dockerfile#L19-L21)
```dockerfile
COPY ./Package.* ./
RUN swift package resolve \
        $([ -f ./Package.resolved ] && echo "--force-resolved-versions" || true)
```

Después compila en modo `release` y copia el ejecutable a `/staging`:

[`Dockerfile:30-35`](../Dockerfile#L30-L35)
```dockerfile
RUN swift build -c release \
        --product VaporAlgebra \
        --static-swift-stdlib \
        -Xlinker -ljemalloc && \
    # Copy main executable to staging area
    cp "$(swift build -c release --show-bin-path)/VaporAlgebra" /staging && \
```

Y copia la carpeta `Resources/`. Esta línea es la razón de que las plantillas `.leaf` lleguen a producción:

[`Dockerfile:49`](../Dockerfile#L49)
```dockerfile
RUN [ -d /build/Resources ] && { mv /build/Resources ./Resources && chmod -R a-w ./Resources; } || true
```

**Etapa final:** una imagen Ubuntu mínima que solo recibe el binario y `Resources/`, dentro de `/app`:

[`Dockerfile:54`](../Dockerfile#L54)
```dockerfile
FROM ubuntu:noble
```

[`Dockerfile:74-77`](../Dockerfile#L74-L77)
```dockerfile
WORKDIR /app

# Copy built executable and any staged resources from builder
COPY --from=build --chown=vapor:vapor /staging /app
```

Railway arranca el contenedor con este comando:

[`Dockerfile:89-90`](../Dockerfile#L89-L90)
```dockerfile
ENTRYPOINT ["./VaporAlgebra"]
CMD ["serve", "--env", "production", "--hostname", "0.0.0.0", "--port", "8080"]
```

## Fase 1: el arranque del servidor

El punto de entrada es el `@main` de `entrypoint.swift`.

1. Se lee el entorno de los argumentos (`--env production`) y se configura el sistema de logs:

   [`Sources/VaporAlgebra/entrypoint.swift:9-10`](../Sources/VaporAlgebra/entrypoint.swift#L9-L10)
   ```swift
   var env = try Environment.detect()
   try LoggingSystem.bootstrap(from: &env)
   ```

2. Se crea la aplicación de Vapor. Por debajo se crean los *event loops* de **SwiftNIO**, que son los hilos que atienden las conexiones:

   [`Sources/VaporAlgebra/entrypoint.swift:12`](../Sources/VaporAlgebra/entrypoint.swift#L12)
   ```swift
   let app = try await Application.make(env)
   ```

3. Se configura la app y se ejecuta el comando `serve`:

   [`Sources/VaporAlgebra/entrypoint.swift:22-23`](../Sources/VaporAlgebra/entrypoint.swift#L22-L23)
   ```swift
   try await configure(app)
   try await app.execute()
   ```

4. Dentro de `configure`, se registra Leaf como motor de vistas y se registran las rutas:

   [`Sources/VaporAlgebra/configure.swift:9`](../Sources/VaporAlgebra/configure.swift#L9)
   ```swift
   app.views.use(.leaf)
   ```

   [`Sources/VaporAlgebra/configure.swift:12`](../Sources/VaporAlgebra/configure.swift#L12)
   ```swift
   try routes(app)
   ```

   `routes(app)` llena el router con una tabla de "método + ruta → closure".

5. `app.execute()` deja el servidor escuchando en `0.0.0.0:8080`. A partir de aquí, el proceso espera peticiones.

---

## Fase 2: abres `https://zplot.com` en el navegador

### 1. DNS y red

- El navegador pregunta al DNS por `zplot.com`, que apunta a la infraestructura de Railway.
- Se abre una conexión **HTTPS** con el *edge proxy* de Railway. **El TLS termina ahí**: la app nunca ve HTTPS.
- El proxy reenvía la petición en **HTTP plano** al puerto 8080 del contenedor, que es el puerto declarado en [`Dockerfile:86`](../Dockerfile#L86) (`EXPOSE 8080`):
  ```
  GET / HTTP/1.1
  Host: zplot.com
  ```

### 2. Dentro del contenedor: SwiftNIO → Vapor

1. **SwiftNIO** acepta la conexión TCP y convierte los bytes en un objeto `Request`.
2. La petición pasa por los middlewares por defecto de Vapor. Estos no están en el código del proyecto, porque Vapor los añade solo:
   - `RouteLoggingMiddleware` escribe una línea de log, que se ve en Railway.
   - `ErrorMiddleware` convierte los errores, como los `Abort(.badRequest)`, en respuestas HTTP.
3. El **router** busca `GET /` y encuentra este closure.

### 3. El handler y Leaf

[`Sources/VaporAlgebra/routes.swift:5-7`](../Sources/VaporAlgebra/routes.swift#L5-L7)
```swift
app.get { req async throws in
    try await req.view.render("index", ["title": "zplot · álgebra"])
}
```

1. `req.view` es Leaf, por lo registrado en `configure.swift:9`.
2. Leaf carga `/app/Resources/Views/index.leaf`.
3. Al parsearlo, ve que hereda de `base.leaf` y que define el bloque `body`:

   [`Resources/Views/index.leaf:1-2`](../Resources/Views/index.leaf#L1-L2)
   ```html
   #extend("base"):
     #export("body"):
   ```

4. Al **renderizar**, mete ese bloque en el hueco que deja `base.leaf`:

   [`Resources/Views/base.leaf:28`](../Resources/Views/base.leaf#L28)
   ```html
   #import("body")
   ```

   Y sustituye el título:

   [`Resources/Views/base.leaf:6`](../Resources/Views/base.leaf#L6)
   ```html
   <title>#(title)</title>
   ```

5. Como el entorno es `production`, Leaf **guarda en caché** las plantillas ya parseadas. La primera visita lee los ficheros del disco y las siguientes van directas a memoria.
6. Se devuelve un `View`, que es un buffer con el HTML, con `Content-Type: text/html`.

### 4. Vuelta al navegador

La respuesta recorre el camino inverso: contenedor → proxy de Railway (que la cifra con TLS) → navegador.

## Fase 3: el navegador procesa el HTML

El servidor solo ha enviado HTML. Ahora el navegador lee el `<head>` y descarga librerías desde CDNs externas.

**Tailwind** genera en el momento el CSS de las clases usadas (`bg-slate-950`, `rounded-lg`…):

[`Resources/Views/base.leaf:7`](../Resources/Views/base.leaf#L7)
```html
<script src="https://cdn.tailwindcss.com?plugins=typography"></script>
```

**KaTeX** se carga y, cuando termina `auto-render`, su `onload` busca texto entre `$...$` y lo convierte en fórmulas:

[`Resources/Views/base.leaf:8-14`](../Resources/Views/base.leaf#L8-L14)
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.css">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/contrib/auto-render.min.js"
        onload="renderMathInElement(document.body, { delimiters: [
          {left: '$$', right: '$$', display: true},
          {left: '$', right: '$', display: false}
        ]})"></script>
```

Por ejemplo, esta fórmula de la portada se ve como notación matemática:

[`Resources/Views/index.leaf:11`](../Resources/Views/index.leaf#L11)
```html
<p class="mt-1 text-sm text-slate-400">Descomposición en primos $n = \prod p_i^{e_i}$.</p>
```

---

## Fase 4: lo que pasa al navegar por la web

Los enlaces del menú están en `base.leaf`:

[`Resources/Views/base.leaf:21-23`](../Resources/Views/base.leaf#L21-L23)
```html
<a href="/factorize" class="hover:text-white">Factorizar</a>
<a href="/plot/factorize/360" class="hover:text-white">Gráfico 2D</a>
<a href="/plot/surface" class="hover:text-white">Superficie 3D</a>
```

Cada clic repite el ciclo de la Fase 2; solo cambia la ruta.

### Clic en "Factorizar" → `GET /factorize`

[`Sources/VaporAlgebra/routes.swift:31-33`](../Sources/VaporAlgebra/routes.swift#L31-L33)
```swift
app.get("factorize") { req async throws in
    try await req.view.render("factorize", ["title": "Factorizar un entero"])
}
```

Solo se pasa `title`, así que `#(n)` sale vacío y el bloque del resultado no aparece:

[`Resources/Views/factorize.leaf:11`](../Resources/Views/factorize.leaf#L11)
```html
<input type="number" id="n" name="n" min="1" required value="#(n)"
```

[`Resources/Views/factorize.leaf:20`](../Resources/Views/factorize.leaf#L20)
```html
#if(result):
```

### Envío del formulario con n = 360

1. El formulario hace un `POST` a la misma ruta, con el cuerpo `n=360`:

   [`Resources/Views/factorize.leaf:8`](../Resources/Views/factorize.leaf#L8)
   ```html
   <form action="/factorize" method="post" class="mt-6 flex flex-wrap items-end gap-3">
   ```

2. Vapor decodifica ese cuerpo en este `struct`:

   [`Sources/VaporAlgebra/routes.swift:35-37`](../Sources/VaporAlgebra/routes.swift#L35-L37)
   ```swift
   struct FactorizeForm: Content {
       let n: Int
   }
   ```

   [`Sources/VaporAlgebra/routes.swift:40`](../Sources/VaporAlgebra/routes.swift#L40)
   ```swift
   let form = try req.content.decode(FactorizeForm.self)
   ```

3. **AlgebraPackage** factoriza el número y se forma el texto `"2^3 · 3^2 · 5^1"`:

   [`Sources/VaporAlgebra/routes.swift:44-46`](../Sources/VaporAlgebra/routes.swift#L44-L46)
   ```swift
   let result = integerFactorization(form.n)
       .map { "\($0.0)^\($0.1)" }
       .joined(separator: " · ")
   ```

4. Leaf vuelve a renderizar la misma plantilla, ahora con `n` y `result`:

   [`Sources/VaporAlgebra/routes.swift:47-51`](../Sources/VaporAlgebra/routes.swift#L47-L51)
   ```swift
   return try await req.view.render("factorize", [
       "title": "Factorizar un entero",
       "n": "\(form.n)",
       "result": result,
   ])
   ```

   Ahora `#if(result)` es verdadero y se muestra el resultado:

   [`Resources/Views/factorize.leaf:20-28`](../Resources/Views/factorize.leaf#L20-L28)
   ```html
   #if(result):
     <div class="mt-8 rounded-lg border border-slate-800 bg-slate-900/60 p-6">
       <h2 class="text-lg font-semibold text-white">Resultado</h2>
       <p class="mt-2 font-mono text-slate-200">
         <span class="text-slate-400">#(n) =</span>
         <span class="text-emerald-400">#(result)</span>
       </p>
     </div>
   #endif
   ```

5. Llega una página HTML completamente nueva. Es un formulario clásico, sin JavaScript ni AJAX.

### Clic en "Gráfico 2D" → `GET /plot/factorize/360`

1. El router extrae `:n = 360` de la URL:

   [`Sources/VaporAlgebra/routes.swift:55`](../Sources/VaporAlgebra/routes.swift#L55)
   ```swift
   guard let n = req.parameters.get("n", as: Int.self), n >= 1 else {
   ```

2. Swift factoriza y construye a mano los arrays en JSON, `"[2,3,5]"` y `"[3,2,1]"`:

   [`Sources/VaporAlgebra/routes.swift:58-60`](../Sources/VaporAlgebra/routes.swift#L58-L60)
   ```swift
   let factors = integerFactorization(n)
   let primesJSON = "[" + factors.map { String($0.0) }.joined(separator: ",") + "]"
   let exponentsJSON = "[" + factors.map { String($0.1) }.joined(separator: ",") + "]"
   ```

3. Leaf los inserta en un bloque JSON dentro del HTML:

   [`Resources/Views/plot-factorize.leaf:11-13`](../Resources/Views/plot-factorize.leaf#L11-L13)
   ```html
   <script id="chart-data" type="application/json">
     {"primes": #(primes), "exponents": #(exponents)}
   </script>
   ```

4. En el navegador se descarga **Plotly**, y el script lee ese JSON y dibuja las barras:

   [`Resources/Views/plot-factorize.leaf:10`](../Resources/Views/plot-factorize.leaf#L10)
   ```html
   <script src="https://cdn.plot.ly/plotly-2.35.2.min.js"></script>
   ```

   [`Resources/Views/plot-factorize.leaf:15-19`](../Resources/Views/plot-factorize.leaf#L15-L19)
   ```js
   const data = JSON.parse(document.getElementById('chart-data').textContent);
   Plotly.newPlot('chart', [{
     x: data.primes.map(String),
     y: data.exponents,
     type: 'bar',
   ```

### Clic en "Superficie 3D" → `GET /plot/surface`

1. El servidor calcula una malla de 41×41 puntos de `z = x² − y²`:

   [`Sources/VaporAlgebra/routes.swift:70-77`](../Sources/VaporAlgebra/routes.swift#L70-L77)
   ```swift
   let steps = 40
   let range = 3.0
   let stride = 2 * range / Double(steps)
   let axis = (0...steps).map { -range + Double($0) * stride }
   var z: [[Double]] = []
   for y in axis {
       z.append(axis.map { x in x * x - y * y })
   }
   ```

2. La malla viaja como JSON dentro del HTML:

   [`Resources/Views/plot-surface.leaf:11-13`](../Resources/Views/plot-surface.leaf#L11-L13)
   ```html
   <script id="chart-data" type="application/json">
     {"x": #(x), "y": #(y), "z": #(z)}
   </script>
   ```

3. Plotly la dibuja en 3D:

   [`Resources/Views/plot-surface.leaf:16-20`](../Resources/Views/plot-surface.leaf#L16-L20)
   ```js
   Plotly.newPlot('chart', [{
     type: 'surface',
     x: data.x,
     y: data.y,
     z: data.z,
   ```

   Rotar el gráfico o hacer zoom ocurre solo en el navegador y no hace nuevas peticiones al servidor.

---

## Resumen visual

```
Navegador ──HTTPS──▶ Railway edge (TLS) ──HTTP:8080──▶ Contenedor Docker
                                                         │
                                 entrypoint.swift → configure.swift
                                                         │
                                                 SwiftNIO (sockets)
                                                         │
                                          Middlewares (log, errores)
                                                         │
                                     Router → closure en routes.swift
                                                         │
                                   AlgebraPackage (cálculo, si aplica)
                                                         │
                       Leaf: Resources/Views/*.leaf + contexto → HTML
                                                         │
Navegador ◀──────────────── HTML ◀───────────────────────┘
   │
   ├─ Tailwind (CDN)  → estilos           (base.leaf:7)
   ├─ KaTeX (CDN)     → fórmulas $...$    (base.leaf:8-14)
   └─ Plotly (CDN)    → gráficos          (plot-*.leaf:10)
```

**La división de trabajo:** el servidor (Swift) hace los cálculos y genera el HTML. El navegador se encarga de los estilos, las fórmulas y los gráficos con librerías que descarga de CDNs.

**Sobre el puerto:** el `Dockerfile` fija el 8080 ([`Dockerfile:90`](../Dockerfile#L90)), pero Railway suele inyectar una variable `PORT`. Si la web funciona, es porque en Railway el puerto de destino del dominio está configurado en 8080.

---

> Las referencias de línea corresponden al estado del código en el commit `e239279`. Si el código cambia, pueden quedar desfasadas.
