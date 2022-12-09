* ###  INTRODUCCIÓN 

A medida que las criptomonedas y la tecnología blockchain se hicieron más populares, Bitcoin, Ethereum y otras redes empezaron a enfrentar desafíos de [escalabilidad](https://academy.binance.com/es/articles/blockchain-scalability-sidechains-and-payment-channels) debido a una mayor demanda. El creciente interés por las aplicaciones descentralizadas y los tokens no fungibles (NFT) hace que dichos desafíos sean particularmente notorios en la blockchain Ethereum. La red a menudo sufre elevados precios del gas y costos de transacción debido al gran tráfico, lo que puede resultar desalentador para muchos usuarios y desarrolladores. 
A pesar de que hay varios equipos que exploran distintas soluciones de escalabilidad para redes blockchain, el equipo de NEAR Protocol (NEAR) está centrado en solventar las limitaciones a través del sharding.

1. Para iniciar a desarrollar nuestro contrato inteligente debemos tener en cuenta que necesitamos algunos requerimientos muy importantes.
Instalamos Ubuntu en nuestra maquina Windows para poder tener acceso a su consola y a si tener una mejor facilidad de trabajo.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/1.png)

2. Tenemos que tener instalado NodeJS, podemos ejecutar el siguiente comando para su instalación. 
* * sudo apt-get install nodejs 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/2.png)
![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/3.png)

3. Un dato que debemos tener en cuenta es que debemos tener instalado el gestor de paquetes NPM, para instalarlo solo debemos ejecutar el siguiente comando: sudo apt install nodejs

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/4.png)

4. Instalamos Yarn, con ayuda de la consola de Ubuntu, ejecutando el siguiente comando.
* * sudo npm install -g yarn

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/5.png)
![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/6.png)

5. Instalamos NEAR-CLI 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/7.png)

6. Instalamos la siguiente herramienta en nuestro Visual Studio Code 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/8.png)

7. Instalamos el plugin para poder trabajar con WebAssembly en Visual Studio Code 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/9.png)

* ###  CODIFICACIÓN 
1.  Creamos un nuevo proyecto en nuestro editor de código favorito 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/10.png)

2. Para iniciar creamos una carpeta la cual la podemos nombrar como gustemos, en nuestro caso vamos a nombrar nuestra carpeta como “assembly” para hacer referencia a nuestro código.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/11.png)

3. Creación de nuestro archivo tipo .JSON: Este archivo de configuración proporciona opciones y configuraciones de CLI para AssemblyScript. 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/12.png)

4. Cuerpo de nuestro JSON para compilar con CLI

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/13.png)

5. Creamos ahora un archivo JSON pero dentro de nuestra carpeta de trabajo, mejor dicho, dentro de nuestra carpeta donde tendremos el código.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/14.png)

6. Este archivo tiene como objetivo especificar las opciones del compilador y los archivos de nivel raíz que son necesarios para compilar proyectos de TypeScript.assemblyassembly/tsconfig.json

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/15.png)

7. Creamos en nuestro directorio el archivo as_types.d.ts que se utiliza para definir los tipos que se utilizaran en nuestro proyecto.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/16.png)

8. Insertamos el siguiente código.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/17.png)

9. Debemos ejecutar el siguiente comando para inicializar nuestro proyecto 
* * yarn init

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/18.png)

10. Creamos una clase con el nombre “model” esto representa el manejo de datos y la lógica de nuestro negocio. 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/19.png)

11. Esta clase representa un producto que se puede listar en un mercado. Contiene propiedades básicas que se necesitan para definir un producto.
* Nuestros contratos inteligentes necesitarán almacenar datos en la cadena de bloques. NEAR ofrece diferentes opciones de almacenamiento dependiendo del caso de uso y el tipo de datos.
* Usaremos la clase que ofrece una gran API para almacenar y recuperar datos de la cadena de bloques. Podemos elegir entre los siguientes tipos de colección:Storagenear-sdk-as
> * PersistentMap - una estructura de datos clave-valor.
> * PersistentVector - una estructura de datos similar a una matriz.
> * PersistentDeque - una cola bidireccional.
> * PersistentUnorderedMap - similar pero con funciones adicionales útiles que nos permiten iterar sobre claves, valores, entradas.PersistentMap
Importamos la clase 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/20.png)

12. Creamos la lógica de nuestro negocio en nuestro caso crearemos una clase producto la cual tiene como función almacenar los atributos etc del producto de la tienda.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/21.png)

13. Agregamos algunos de sus atributos 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/22.png)

14. Las siguientes líneas de código le asignando el valor introducido a un objeto Product y lo retorna. 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/23.png)

15. Algo que tenemos que asignar a nuestra clase es la siguiente anotación: [.@NearBindGen](mailto:.@NearBindGen), esto hace que nuestra clase sea realizable para que se pueda persistir en el nivel de la cadena de bloques.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/24.png)

16. productsStorage` - es una estructura de datos clave-valor que los vendedores utilizan para almacenar productos. Almacenamos en una estructura Map<clave, valor> la lista de productos pensando en una mayor facilidad de manejo de los datos.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/25.png)

17. Creamos la clase cliente.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/26.png)

18. Creamos un método para asignar los valores de un cliente, cargar los atributos.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/27.png)

19. Poblamos los campos y retornamos el objeto Client

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/28.png)

20. `productsStorage` - es una estructura de datos clave-valor que los vendedores utilizan para almacenar clientes. Almacenamos en una estructura Map<clave, valor> la lista de productos pensando en una mayor facilidad de manejo de los datos. En este caso retornamos la lista de los clientes 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/29.png)

21. Creamos un nuevo archivo con el nombre de controller con extensión .ts, dentro de este archivo tendremos los métodos correspondientes para realizar las operaciones pertinentes.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/30.png)

22. Importamos los archivos que acabamos de crear para hacer uso de ellos, en las siguientes líneas de código se muestra.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/31.png)

* ### MÉTODOS DE PRODUCTOS 
1. Creamos una función para obtener un producto en base al ID, si lo encuentra lo retorna, pasamos como parámetro el ID del producto que deseamos encontrar

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/32.png)

* Creamos las funciones pertinentes para el correcto funcionamiento, creamos una función para comprar un producto con el ID.

2. En el siguiente método, primero obtenemos el producto, le pasamos como parámetro del Producto y el resultado lo almacenamos en un Objeto de tipo Product, después con un condicional IF verificamos si encontró el producto o no, si el producto es NULL quiere decir que no lo encontró y mandamos un mensaje de error.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/33.png)

3. Con otro condicional verificamos si el pago corresponde con el precio del producto.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/34.png)

4. Por ultimo si todo está correcto, realizamos el depósito de coins al propietario del producto.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/35.png)

5. Método para agregar un producto a nuestra lista de inventario, este método recibe como parámetro un Objeto de tipo Product

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/36.png)

6. Creamos un storedProduct el cual es un objeto que consiste en almacenar la respuesta de la búsqueda en nuestro mapa de Products y verificar si se encuentra ya ese producto que intentamos agregar al inventario.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/37.png)

7. Con un condicional verificamos si se encuentra ese producto o no dentro de nuestro Map, en este caso, si el objeto es diferente a NULL es porque ya se encuentra un producto similar al que deseamos agregar, si entra al condicional mandamos un mensaje de Error.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/38.png)

8. Si en dado caso nuestro producto que intentamos agregar al inventario no existe, procedemos a agregarlo a nuestra BlockChain.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/39.png)

9. Por ultimo para nuestros productos creamos un método que nos retorna un arreglo con todos sus productos, esto con el fin de poder obtener con un solo método los productos y así en un futuro en el FrontEnd consumirlos.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/40.png)

* ### MÉTODOS CLIENTE

1. Creamos un método para obtener un cliente en específico.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/41.png)

2. Creamos un método para poder agregar un cliente, el cual se encarga de verificar si existe, en dado caso que no exista en nuestra BlockChain lo agrega automáticamente.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/41.png)

* ### RESULTADOS 
1. Código y documentación almacenada en GitHub.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/imagen/42.png)

* ### CONCLUSIÓN 

Como conclusión final después del desarrollo de nuestro contrato inteligente, el cual consiste en una tienda Online que permitirá conectar a los vendedores Oaxqueños con el mundo de la BlockChain, el desarrollo de esta práctica fue sinceramente compleja para el equipo de desarrollo principalmente porque no se había trabajado con estas tecnologías, como por ejemplo TypeScript, se desconocía la sintaxis y la forma de trabajo y en cuento hablar de la tecnología NEAR es una tecnología nueva, posiblemente contábamos con los conocimientos básicos y la documentación pertinente pero el ponerlo a la práctica es algo diferente por lo cual fue un rato para el equipo pero al final del todo se cumplió con el objetivo establecido por el Sprint.
Cada uno de los miembros del equipo aporto de sus conocimientos para lograr realizar un gran trabajo, principalmente aportaron con las ideas del esquema del desarrollo. Con la realización de esta práctica queda claro que el desarrollo Web3.0 en ciertos puntos tiene sus ventajas y desventajas, no es ni mejor ni peor, simplemente es otra forma de desarrollar software, y como programadores estamos satisfechos con nuestro trabajo en espera del siguiente Sprint para realizar las pruebas y realizar el deploy.