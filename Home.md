Comunicación entre dos activitys;
En la clase principal se crea un método en el que se referencia a la nueva activity en un "Intent" en el que irá lo que queramos compartir con la nueva activity y la iniciaremos con el startActivityForResult().
La nueva activity tratará lo recibido , volverá a la inicial cerrandose a si misma "finish()".

