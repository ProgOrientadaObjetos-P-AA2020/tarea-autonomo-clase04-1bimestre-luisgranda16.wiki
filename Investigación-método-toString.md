# Método toString

### Lo primero que tienes que saber es que el método toString() es un método de la clase Object. Como todos los objetos en Java heredan de dicha clase, todos ellos tienen acceso a este método. Siempre y cuando la referencia que utilices no apunte a null, llamar al método toString() va a compilar:
![](https://cdn.discordapp.com/attachments/704512523650727966/709400312661803008/unknown.png)

### También hay otras maneras de llamar al método toString() de manera implícita. Por ejemplo, siempre que intentes imprimir o transformar a String un objeto, estarás utilizando el método toString():
![](https://cdn.discordapp.com/attachments/704512523650727966/709402600197587046/unknown.png)

### Se tiene en cuenta que utilizar la llamada implícita (mediante String.valueOf() o System.out.println()) sigue precisando que la referencia esté inicializada, ya que, de lo contrario, verás el siguiente aviso de error:
![](https://cdn.discordapp.com/attachments/704512523650727966/709403775617597480/unknown.png)

### Al momento de imprimir un objeto con el método toString() en Java se obtiene un resultado similar a este:
![](https://cdn.discordapp.com/attachments/704512523650727966/709404942401536091/unknown.png)

### Para implementar un método propio toString() en Java solo tienes que tener en cuenta que este método es, en primer lugar, público; en segundo lugar, que devuelve un String y, por último, que no acepta ningún parámetro.
![](https://cdn.discordapp.com/attachments/704512523650727966/709406003745259670/unknown.png)

### Bibliográfica:
https://n9.cl/z59v