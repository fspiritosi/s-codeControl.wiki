## Actulización de DB local

##### Actualizar la rama local con dev

```bash
git pull origin dev

```

Esto asegura que tenemos la ultima migración que se encuentra en producción.

Una vez tengamos la ultima migración en nuestro local, se debe correr

```bash
npx supabase migration up

```

## Subir cambios a la DB

_PREVIO SE DEBE ASEGURAR TENER LA DB ACTUALIZADA_

Esto actualiza nuestra base de datos local igualandola con la de producción, pero mantiene los cambios que hayamos realizado en local.

##### Crear la migración de los ultimos cambios

```bash
npx supabase db diff -f nombreDeLaMigracion

```

##### Enviar los cambios de la migración a producción

```bash
npx supabase db push

```

##### Crear un commit de la rama con la nueva migración.

```bash
git  add .
git commit -m "nombre del Commit"
git push

```

##### Crear un PR para incluir los cambios de la migración en DEV.
