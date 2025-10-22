## ¿Qué es este proyecto?

El código tiene como objetivo entrenar un modelo para que catalogue comentarios bajo una de dos etiquetas, rumor y no rumor.
> Esto se hizo con ayuda del dataset ***dataset_train_val.csv***

### Columnas del dataset

> **text | is_rumor | user.handle | topic**

# ¿Que proceso se llevo a cabo?

Se busco llevar a acabo la limpieza de datos nulos en el archivo. Dichos datos se detectaron en las columnas **is_rumor** y **user.handle**, para posteriormente eliminarlos debido a que se considero que no aportaban lo suficiente al entrenamiento.

Por otro lado, los datos nulos se detectaron en excesiva cantidad dentro de la columna **topic**, pero en lugar de eliminarlos se opto por eliminar la columna, debido a que no se considero indispensable para el entrenamiento.

Una vez se limpiaron los datos, se procedió con el entrenamiento del modelo y la vectorización del mismo (95% de los datos se destinaron al entrenamiento).
