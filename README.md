# web/ — la página de próximamente en GitHub Pages

Un solo archivo autocontenido más los iconos. Sin servidor, sin compilación, sin
dependencias.

    index.html        la página (tipografías, estilos y código dentro)
    CNAME             el dominio: efra.codes
    .nojekyll         evita que GitHub procese el sitio con Jekyll
    favicon-32.png    icono de la pestaña
    favicon-16.png
    favicon-48.png
    og-image.png      imagen para cuando compartan el enlace

## Publicar

1. **Crea el repositorio** en GitHub: público, nombre `efra-codes-web` (o `efra.codes`).
2. **Sube el contenido de esta carpeta a la raíz** de la rama `main` — no la carpeta
   `web` entera: `index.html` tiene que quedar en la raíz del repositorio.

   Con la web de GitHub: *Add file → Upload files*, arrastra los archivos, *Commit*.
   Ojo: la web de GitHub no sube archivos que empiezan por punto, así que `.nojekyll`
   créalo con *Add file → Create new file* y el nombre `.nojekyll` (vacío).

   Por terminal:

       git init
       git add -A
       git commit -m "Página de próximamente"
       git branch -M main
       git remote add origin https://github.com/TUUSUARIO/efra-codes-web.git
       git push -u origin main

3. **Activa Pages**: Settings → Pages → Source *Deploy from a branch*, rama `main`,
   carpeta `/ (root)`. Guarda. En un minuto tienes
   `https://tuusuario.github.io/efra-codes-web/`.
4. **Dominio propio**: Settings → Pages → Custom domain → `efra.codes`. El archivo
   `CNAME` ya lo lleva puesto, así que debería reconocerlo solo.
5. **DNS** en tu registrador, para el dominio raíz `efra.codes`, cuatro registros `A`:

       185.199.108.153
       185.199.109.153
       185.199.110.153
       185.199.111.153

   Y un registro `CNAME` de `www` apuntando a `tuusuario.github.io`.

6. Cuando el dominio resuelva (de diez minutos a unas horas), vuelve a Settings → Pages
   y marca **Enforce HTTPS**. Si la casilla está gris, espera y recarga: GitHub todavía
   está emitiendo el certificado.

## Antes de publicar

- [ ] Poner las URL reales en los cinco botones (ahora son `#`).
- [ ] El formulario de correo **no envía nada** por sí solo: conéctalo a un servicio
      (Buttondown, Mailchimp, Formspree) o apágalo desde Tweaks en el archivo editable.
- [ ] Confirmar "Video nuevo cada martes".

## Cambiar algo

Edita **efra.codes Proximamente.dc.html** en el proyecto y pídeme que recompile
`web/index.html`; luego vuelve a subir ese archivo. No edites `index.html` a mano:
está compilado y se sobrescribe.
