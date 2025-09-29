# Escáner de Red - Proyecto de Redes

## 📌 Descripción
Esta aplicación permite **escanear un rango de direcciones IP** dentro de una red para identificar qué dispositivos están activos.  
Utiliza comandos `ping` para comprobar la conectividad y realiza consultas DNS para obtener el nombre de cada equipo cuando es posible.  

Además, integra comandos **`netstat`** para mostrar información adicional sobre la red:  
- Conexiones activas  
- Puertos abiertos  
- Tabla de enrutamiento  

La interfaz gráfica fue desarrollada en **Java Swing**, es simple y amigable, permitiendo ingresar las IPs de inicio y fin del rango, y mostrando los resultados en una tabla junto con una barra de progreso.

---

## ⚙️ Funcionalidades
- ✅ Validación de direcciones IP ingresadas  
- ✅ Escaneo secuencial de IPs mediante `ping`  
- ✅ Resolución de nombre del host (DNS)  
- ✅ Visualización en tabla con:  
  - Dirección IP  
  - Nombre del equipo  
  - Estado (Conectado / No responde)  
  - Tiempo de respuesta en milisegundos  
- ✅ Barra de progreso del escaneo  
- ✅ Botón para limpiar resultados y campos  

### 🔹 Nuevas funciones de Netstat
- Mostrar conexiones activas  
- Mostrar puertos abiertos  
- Mostrar tabla de enrutamiento  

---

## 🛠️ Tecnologías utilizadas
- **Lenguaje**: Java  
- **Interfaz gráfica**: Swing  
- **Comandos del sistema operativo**: `ping` y `netstat`  
- **Resolución DNS**: clase `InetAddress`  

---

## 🚀 Cómo usar
1. Clonar o descargar el repositorio.  
2. Compilar el archivo fuente `NetworkScanner.java`:  
   ```bash
   javac NetworkScanner.java
Ejecutar la aplicación:

bash
Copiar código
java NetworkScanner
Ingresar el rango de IPs a escanear.

Presionar Escanear para iniciar.

Visualizar los resultados en la tabla (con la barra de progreso en la parte inferior).

Usar los botones de Netstat para consultar información de la red:

Conexiones activas

Puertos abiertos

Tabla de enrutamiento

Presionar Limpiar para borrar resultados y reiniciar los campos.

📝 Ejemplo práctico
Escaneo de una red local típica:

IP Inicio: 192.168.1.1

IP Fin: 192.168.1.254

El programa recorrerá todas las IPs de ese rango, mostrando cuáles responden al ping, su nombre (si está disponible) y el tiempo de respuesta.

⚠️ Nota
El programa utiliza comandos nativos del sistema operativo, por lo que debe ejecutarse en un entorno compatible con ping y netstat.

Funciona en Windows, Linux y MacOS (los comandos se adaptan automáticamente según el sistema).

No requiere permisos especiales, salvo la capacidad de ejecutar comandos ping y netstat.

🔮 Mejoras futuras
Implementar escaneo paralelo para acelerar el proceso.

Añadir opción para exportar resultados a CSV o TXT.

Mejorar la interfaz con filtros y ordenación dinámica.

Permitir configuraciones avanzadas (timeout, número de pings, etc.).
