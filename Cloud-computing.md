# Descripción de la actividad:
Usar algún servicio de cómputo en la nube que permita usar como sistema operativo linux. En el servidor creado desarrolle todas las actividades que se realizaron durante el curso en las que está involucrado OpenMP  (actividades 1.1, 1.2, 2.1 y 2.2) y ejecutelas. Compare los resultados de su equipo, con respecto al servidor que tiene en operación.

# Cloud Computing:
La definición de cloud computing es ofrecer servicios a través de la conectividad y gran escala de Internet. La computación en la nube democratiza el acceso a recursos de software de nivel internacional, pues es una aplicación de software que atiende a diversos clientes. 

# Proceso para la creación de una cuenta en Google cloud:
### Primeramente se entra a la página cloud.google.com y da clic en "Empezar gratis".
![Inicio](https://user-images.githubusercontent.com/100893800/203648793-ca10ac73-4d1a-40bf-b976-b0edc1a4b74f.png)

### Posteriormente se llenan los campos mostrados con la información requerida.
![paso1](https://user-images.githubusercontent.com/100893800/203648897-8b1017ef-c52f-47dc-a534-cfe5b8667445.png)

![Paso 2](https://user-images.githubusercontent.com/100893800/203649224-e075b98f-9dae-4c4f-845e-6016f3f29ffa.png)
### Finalmente tendrás acceso a la plataforma de Google Cloud.
![Pagina de Google cloud](https://user-images.githubusercontent.com/100893800/203649420-504ef6e3-4565-469b-be81-d6783a0d4290.png)

# Proceso para crear una computadora en la nube usando Google Cloud:
### Para crear una computadora en la nube primeramente debemos de Crear una instancia de máquina virtual, para esto vamos a la barra lateral, damos clic en "Compute Engine", y después se da clic en "Instancias de VM".

![Instancia de maquina virtual](https://user-images.githubusercontent.com/100893800/203649661-7a254c69-ad9a-4c54-acc9-e8d8645cee13.png)

### En la nueva página que nos aparece, damos clic en "Crear instancia".

![Crear instancia](https://user-images.githubusercontent.com/100893800/203649702-c3b68980-89eb-4b30-8166-0b347851b627.png)

### Posteriormente seleccionamos las características que mejor nos vengan.
![caracteristicas 1}](https://user-images.githubusercontent.com/100893800/203649788-3346f211-d064-450c-b44d-f0145bd9d248.png)

### Se selecciona que el disco de arranque posea una distribución de Linux, en este caso se eligió la versión 18.04 LTS de Ubuntu. 
![Disco de arranque](https://user-images.githubusercontent.com/100893800/203649818-0db8a4ca-84d9-4e70-9ab2-659ef693e98b.png)

### Una vez listas las características damos clic en "Crear".
![crear caracteristicas](https://user-images.githubusercontent.com/100893800/203649869-e464b328-1d37-4b1d-9c1c-7c556e9d64f9.png)

### Como podemos observar en la siguiente imágen, nuestra instancia de máquina virtual estaría lista para usar.
![ssh](https://user-images.githubusercontent.com/100893800/203649971-3803f4dc-103c-474c-8a8d-3d09b1be5059.png)

# Proceso para ejecutar la terminal e instalar GCC para compilar y ejecutar programas:
### Primeramente damos clic en SSH y luego damos clic en "Abrir en otra ventana del navegador"
![ssh 2](https://user-images.githubusercontent.com/100893800/203649997-55ca084c-3d00-4059-b6fd-92c768e0be60.png)

### Una vez abierta la terminal utilizamos el comando "sudo apt-get install gcc" y "Y" cuando aparezca la opción para continuar con la instalación. Así ya tendríamos listo el compilador para programas escritos en lenguaje C, que además nos serviría para poder ejecutar archivos que contengan directivas de OpenMp.
![GCC install](https://user-images.githubusercontent.com/100893800/203650097-e40e2ee2-889c-4bb2-b6bb-3cac83123a27.png)

# Carga y ejecución de los archivos:
## Actividad 1.1

### Primeramente se ejecuta el programa de esta actividad en nuestro equipo principal, esto para ver el tiempo que tarda en hacer el proceso total de la operación para obtener el cálculo de pi. El tiempo total fue de 0.96 segundos.
![Prueba terminal ](https://user-images.githubusercontent.com/100893800/203650430-f8102af5-c5f0-40bc-a45e-f09f279485dc.png)

### Posteriormente procedemos a cargar el archivo correspondiente dentro de nuestra computadora virtual.
![Carga de archivo](https://user-images.githubusercontent.com/100893800/203650548-2ab63342-f23d-4518-b15a-5452a0369ae8.png)

### Mediante el comando "nano" verificamos que el archivo cargado es el que corresponde a la actividad deseada.
![Vista de archivo en Linux](https://user-images.githubusercontent.com/100893800/203650578-de0b4a6d-3c80-4d2f-8a86-1077d268e2fe.png)

### Una vez cargado el archivo procedemos a ejecutarlo y vemos que la operación tomó 1.22 segundos en completarse en nuestra máquina virtual.
![Terminal Linux](https://user-images.githubusercontent.com/100893800/203650599-dca2ec9d-cf7a-47d5-8031-afb3c48c0dd0.png)

### Para ambas pruebas se utilizó un valor de paso igual a 1000000000 y un valor para los threads de 50. 

## Actividad 1.2

### Primeramente se ejecuta el programa de esta actividad en nuestro equipo principal, esto para ver el tiempo que tarda en hacer el proceso total de la operación para obtener la solución numérica de una ecuación diferencial de primer orden en un rango determinado. El tiempo total fue de 0.062 segundos para la primera ecuación y 0.066 segundos para la segunda ecuación.
![Prueba termina l](https://user-images.githubusercontent.com/100893800/203650637-2123e0b7-194f-4c7e-9ea3-9f19ff208cc5.png)

### Posteriormente procedemos a cargar el archivo correspondiente dentro de nuestra computadora virtual.
![CArga del archivo ](https://user-images.githubusercontent.com/100893800/203650755-76b9b8c0-1ff4-432a-a2dd-65c74d56cc93.png)

### Mediante el comando "nano" verificamos que el archivo cargado es el que corresponde a la actividad deseada.
![Prorgrama en el entorno de Linux](https://user-images.githubusercontent.com/100893800/203650776-1b410d34-f83e-4aea-bf83-44905692a15a.png)

### Una vez cargado el archivo procedemos a ejecutarlo y vemos que el cálculo para la ecuación 1 le tomó 0.06385 segundos y para la ecuación 2 le tomó 0.08815 en completarse en nuestra máquina virtual.
![Prueba en Linux](https://user-images.githubusercontent.com/100893800/203650802-d9b29a44-d8bb-4a96-a5f4-ae814a735189.png)

### Para ambas pruebas se utilizaron las mismas ecuaciones y un valor de 21500 para cada unos de los 6 threads utilizados.

## Actividad 2.1

### Primeramente comenzamos ejecutando el archivo fuente en nuestro equipo principal para ver el tiempo que le toma a la computadora ejecutar este programa, dicho programa realiza el efecto espejo con 20 diferentes imágenes de más de 2000 pixeles por lado y además las muestra en blanco y negro. El tiempo total para las 20 imágenes fue de 209.074 segundos.
![Prueba en terminal ](https://user-images.githubusercontent.com/100893800/203650856-859e4c9d-ff9c-4dbd-bade-1d9bffc5e913.png)

### Posteriormente procedemos a cargar las imágenes BMP utlizadas correspondientes, así como el archivo fuente dentro de nuestra computadora virtual.
![Carga de archivos correspondientes](https://user-images.githubusercontent.com/100893800/203650876-0366a015-d78d-4a11-a9be-6da78924f1ff.png)

### Mediante el comando "nano" verificamos que el archivo cargado es el que corresponde a la actividad deseada.
![Código en el entorno de Linux ](https://user-images.githubusercontent.com/100893800/203658108-37bb7ad3-3b65-488c-a8cf-64c125c9fe93.png)

### Una vez cargado el archivo procedemos a ejecutarlo y vemos que el tiempo total para procesar las imágenes fue de 64.497 segundos.
![Prueba en Linux](https://user-images.githubusercontent.com/100893800/203662305-53becdab-1f62-42b4-8ae9-c4d6cb0337ad.png)

### Se utilizaron las mismas imágenes para ambas pruebas.

## Actividad 2.2

### Primeramente se ejecutó el archivo fuente original para conocer tiempo que le tomó a la computadora principal el realizar el efecto de desenfoque a dos imágenes diferentes para posteriormente convertirlas en gif. El tiempo total fue de . . .
![terminal prueba ](https://user-images.githubusercontent.com/100893800/203852360-e3bbb0d4-9441-42fe-920a-f915c7fa139a.png)

### Posteriormente procedemos a cargar las imágenes BMP utlizadas correspondientes, así como el archivo fuente dentro de nuestra computadora virtual.
![carga de archivos ](https://user-images.githubusercontent.com/100893800/203852388-c4ae48a0-5684-44c4-9896-448c4c9dcc8d.png)

### Una vez cargado el archivo procedemos a ejecutarlo y vemos que el tiempo total para procesar las imágenes fue de 1468 segundos.
![Prueba en Linux ](https://user-images.githubusercontent.com/100893800/203857180-a59a55c3-b9c0-4b11-8f39-61ed562770c1.png)

### Se utilizaron las mismas imágenes para ambas pruebas.


