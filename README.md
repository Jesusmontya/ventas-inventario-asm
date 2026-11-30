# Sistema de ventas e inventario en ensamblador

Proyecto de la Unidad 2 para gestionar un catálogo de productos, sus existencias y ventas desde consola.

## Integrantes

- Jesus Pavel Montoya Cerpa
- Jesus Dadynirt Gamez Guerrero
- Noel Sebastian Rodriguez Sainz

## Contenido

- `VentasInventario.slnx`: solución de Visual Studio.
- `VentasInventario/VentasInventario.vcxproj`: proyecto de Visual Studio (MASM + Irvine32).
- `VentasInventario/VentasInventario.asm`: código fuente MASM x86.
- `inventario-inicial.txt`: catálogo y existencias de referencia.
- `INFORME.md`: informe breve de diseño y funcionamiento.
- `PRUEBAS.md`: tabla de entradas, resultados esperados y resultados obtenidos.

## Requisitos

- Windows.
- Visual Studio con las herramientas de C++ de escritorio y MASM (`ml.exe`).
- La biblioteca **Irvine32**, configurada siguiendo la instalación indicada por el curso.

## Compilación y ejecución en Visual Studio

1. Instale la biblioteca Irvine32 en `C:\Irvine` (el proyecto ya apunta a esa ruta para `Irvine32.inc` y `Irvine32.lib`). Si está en otra carpeta, ajuste *Propiedades del proyecto → Microsoft Macro Assembler → Include Paths* y *Vinculador → Directorios de bibliotecas adicionales*.
2. Abra `VentasInventario.slnx` (si su versión de Visual Studio no admite ese formato, abra `VentasInventario/VentasInventario.vcxproj`).
3. El proyecto usa el conjunto de herramientas v145; si Visual Studio lo solicita, acepte reasignarlo al que tenga instalado.
4. Seleccione **Debug | x86 (Win32)**.
5. Compile con **Ctrl + Shift + B** y ejecute con **Ctrl + F5**.

El programa crea o actualiza `inventario.bin` al usar la opción 6. Ese archivo guarda los stocks como datos binarios y se vuelve a cargar al iniciar la aplicación.

## Funciones incluidas

1. Alta de productos (máximo 10), validando código y duplicados.
2. Consulta por índice y listado del inventario.
3. Venta con validación de existencia y descuento de 2% desde 5 unidades.
4. Recepción de mercancía sin exceder 100 unidades por producto.
5. Resumen de unidades, valor de inventario e ingresos de la sesión.
6. Persistencia de existencias en archivo.

## Uso rápido

Al iniciar aparece el menú. Para una venta, seleccione `3`, indique el índice de producto mostrado en pantalla y la cantidad. Para guardar existencias, seleccione `6`. El importe se maneja internamente en centavos para evitar errores de redondeo.
