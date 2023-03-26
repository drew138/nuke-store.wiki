# Funcionalidades:

## 1. Búsqueda de bombas por nombre:

Esta funcionalidad permite a los usuarios buscar bombas nucleares a través de un sistema de filtrado por nombre. Los usuarios pueden ingresar el nombre o parte del nombre de la bomba en el segmento de búsqueda que se encuentra arriba a la derecha de la página y recibir una lista de resultados que contienen las bombas que coinciden con la búsqueda. La funcionalidad se encuentra también disponible en el panel de administración.

## 1.1. Aplicación:

![image](https://user-images.githubusercontent.com/69641274/227812018-7b1976ac-7ee8-4e87-9d61-87b1d4e12d62.png)

![image](https://user-images.githubusercontent.com/69641274/227812028-29805287-3ca7-4080-ae75-1bbb12e328be.png)

## 1.2. Panel de Administración:

![image](https://user-images.githubusercontent.com/69641274/227812305-dfcc3a17-77fb-414b-8af1-ec04bc922e56.png)

![image](https://user-images.githubusercontent.com/69641274/227812312-b1a89606-0a6a-4e8e-887a-4df9de3f5225.png)

## 2. Megatones acumulados y competencia entre usuarios:
Cada usuario tiene una cantidad acumulada de megatones en función de las bombas que ha comprado. Esta cifra se puede comparar con la de otros usuarios, lo que permite determinar quién ganaría en un enfrentamiento hipotético en una guerra nuclear.

![image](https://user-images.githubusercontent.com/69641274/227811945-8fb60b35-8333-4b1f-98aa-1b58b7c8ca4b.png)

![image](https://user-images.githubusercontent.com/69641274/227811986-369360c5-7455-4d1a-9ff4-ed31b2e0a991.png)


## 3. Generación de facturas y descarga en diferentes idiomas:
Cuando un usuario realiza una compra de bombas, se genera una factura en base a la orden que realizó, que muestra la cantidad de cada bomba adquirida, el precio unitario de la bomba, el total por bomba y el total general de la compra. La factura también incluirá información de la fecha en que se generó el PDF. Dependiendo del idioma seleccionado, se podrá descargar la factura en formato PDF en ruso, inglés, japonés, francés o chino. Aunque hay una limitante con los idiomas chino y japonés, ya que sus caracteres no son capaces de ser renderizados.
![image](https://user-images.githubusercontent.com/69641274/227812079-1c3bce69-2da1-4f01-bf85-2e87e1a4f083.png)
![image](https://user-images.githubusercontent.com/69641274/227812093-92db52c6-5aaf-4e24-8211-fae90033518e.png)

### 3.1. Versión en inglés:

![image](https://user-images.githubusercontent.com/69641274/227812125-8de06841-039c-42a4-872a-9b19697f8568.png)
### 3.2. Versión en ruso:

![image](https://user-images.githubusercontent.com/69641274/227812165-a8b36717-7458-417c-85c2-0bff74e0cb61.png)
### 3.3. Versión en japonés:

![image](https://user-images.githubusercontent.com/69641274/227812148-546892ae-419d-4e74-a658-850e2b3cbfc1.png)


## 4. Perfiles de usuario:
Los usuarios pueden ver su perfil, incluyendo el nombre, país, cantidad de bombas en su poder, imágenes de las bombas y una imagen sí mismos. Además, se ofrece un botón para comparar el armamento con otros usuarios, conectando directamente con la funcionalidad 2. Si un usuario ve su propio perfil, también podrá ver su saldo a favor y el botón de comparar armamento será eliminado.

### 4.1. Perfil propio:

![image](https://user-images.githubusercontent.com/69641274/227811876-9c669ee6-d37f-4ce8-8ea7-9b79a485f858.png)

### 4.2. Perfil de otro usuario:

![image](https://user-images.githubusercontent.com/69641274/227811921-81178382-fa0e-48cd-80b9-9984c5aafd0b.png)

## 5. Mapa del mundo con información de megatones por país:
Se ha integrado un mapa del mundo interactivo, soportado por Google Charts, en el que se muestran los países coloreados en función de la cantidad de megatones acumulados por los usuarios residentes en cada país. A medida que los usuarios de un país adquieren más armamento, la intensidad del color en el mapa aumenta, reflejando el total de megatones del país.

![image](https://user-images.githubusercontent.com/69641274/227811831-4c0553a7-a2e7-4fca-88b8-de07e45af231.png)
