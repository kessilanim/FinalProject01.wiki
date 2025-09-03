# 🐝 Descripción 
Este proyecto es una aplicación de consola en C++ que implementa un menú interactivo con cuatro programas diferentes. El usuario puede seleccionar cualquiera de las opciones, ejecutar el programa correspondiente y volver al menú principal después de cada ejecución.

# 🐝 Estructura 

## de Archivos del Proyecto
- **main.cpp** - Archivo principal que contiene el menú y las funciones de los programas
- **launch.json** - Configuración para depuración en VSC
- **tasks.json** - Configuración para compilación en VSC
- **c_cpp_properties.json** - Configuración del compilador e IntelliSense
- **FinalProject.exe**

## de Código
```
main.cpp
├── main()
│   ├── Menú principal con switch
│   └── Bucle do-while para navegación
├── programa1()
│   └── Operaciones con números complejos
├── programa2()
│   └── Contador de palabras
├── programa3()
│   └── Cálculo de círculo
└── programa4()
    └── Cálculo de promedio
```
_URL Pendiente de los archivos_

# 🐝 Requisitos
* Compilador **MinGW-w64** versión 13.2.0 o superior
* Visual Studio Code versión 1.103.2 o superior con la extensión C/C++ (Microsoft) instalada

_En caso de no contar con alguno de estos requisitos ver la sección "[Solución de Problemas Comunes](https://github.com/kessilanim/FinalProject01/wiki/_new#soluci%C3%B3n-de-problemas-comunes)"_ 

# 🐝 Funcionalidades

1. **Programa 1: Calculadora**: Realiza operaciones aritméticas básicas con números complejos  
2. **Programa 2: Contador de Palabras Recurrentes**: Cuenta la frecuencia de las palabras dentro de una frase
3. **Programa 3: Cálculo de Círculo**: Calcula área y perímetro de un círculo dado su radio  
4. **Programa 4: Cálculo de Promedio**: Calcula el promedio de 5 calificaciones ingresadas

# 🐝 Compilación y Ejecución

## Desde Visual Studio Code
1. Abrir el archivo main.cpp
2. **Compilar:** Ctrl+Shift+B
3. **Ejecutar:** F5 (modo depuración) o Ctrl+F5 (ejecución normal)

## Desde Línea de Comandos

1. **Compilar:**
`g++ -o Final main.cpp`

2. **Ejecutar:**
`./Final.exe`

## Desde el sistema operativo
1. Compilar con cualquiera de las dos opciones anteriores.
2. Dar doble click en el archivo ejecutable (.exe) generado en la carpeta del proyecto (si se compiló desde Línea de Comandos, debería llamarse "Final.exe")

# 🐝 Manual de Usuario

## Flujo del Menú Principal
1. Al ejecutar el programa se muestra un menú con 5 opciones numeradas
2. El usuario selecciona una opción ingresando el número correspondiente:
   - Opciones 1-4: Ejecutan programas específicos
   - Opción 5: Finaliza la aplicación
3. Se ejecuta el programa o acción correspondiente a la selección
4. Al finalizar cada programa, presiona Enter para volver al menú principal
5. Repite los pasos 2-4 hasta seleccionar la opción 5 (Salir)

## Flujo del Programa 1: Calculadora
1. Al ejecutar el programa se muestra un menú con 5 opciones numeradas
2. Selecciona la opción 1 en el menú principal
3. Se muestra un submenú con 7 opciones de operaciones
4. Introduce los números complejos:
   - Selecciona opción 1 para ingresar el primer número
   - Ingresa parte real y luego parte imaginaria
   - Selecciona opción 2 para ingresar el segundo número
5. Selecciona la operación deseada (opciones 3-6):
   - 3: Suma de los dos números
   - 4: Resta de los dos números  
   - 5: Multiplicación de los dos números
   - 6: División de los dos números
6. Visualiza el resultado de la operación en pantalla
7. Presiona Enter para volver al submenú
8. Selecciona la opción 7 para regresar al menú principal

## Flujo del Programa 2: Contador de Palabras
1. Al ejecutar el programa se muestra un menú con 5 opciones numeradas
2. Selecciona la opción 2 en el menú principal
3. Ingresa la primera frase:
   - Escribe palabra por palabra
   - Presiona Enter después de cada palabra
   - Escribe "0" y presiona Enter para finalizar
4. Ingresa la segunda frase:
   - Mismo proceso que el paso anterior
   - Escribe "0" y presiona Enter para finalizar
5. El programa procesa automáticamente la información
6. Visualiza los resultados:
   - Muestra cada palabra de la segunda frase
   - Indica cuántas veces aparece en la primera frase
7. Presiona Enter para volver al menú principal

## Flujo del Programa 3: Cálculo de Círculo
1. Al ejecutar el programa se muestra un menú con 5 opciones numeradas
2. Selecciona la opción 3 en el menú principal
3. Ingresa el valor del radio cuando se solicite
4. El programa calcula automáticamente:
   - El área del círculo (π × radio²)
   - El perímetro del círculo (2 × π × radio)
5. Visualiza ambos resultados en pantalla
6. Presiona Enter para volver al menú principal

## Flujo del Programa 4: Cálculo de Promedio
1. Al ejecutar el programa se muestra un menú con 5 opciones numeradas
2. Selecciona la opción 4 en el menú principal
3. Ingresa 5 calificaciones una por una:
   - Cada calificación debe estar entre 5 y 10
   - Si ingresas un valor fuera de rango, se solicitará nuevamente
4. El programa calcula automáticamente el promedio
5. Visualiza los resultados:
   - Muestra el promedio calculado
   - Indica si es APROBADO (≥6) o REPROBADO (<6)
6. Presiona Enter para volver al menú principal

## Notas Sobre Uso
1. Siempre presiona Enter después de ingresar cada valor
2. Sigue las instrucciones en pantalla para cada programa
3. Los valores deben ser numéricos cuando se soliciten números
4. Para salir completamente del programa, selecciona la opción 5 en el menú principal
5. Puedes ejecutar múltiples programas en una misma sesión sin cerrar la aplicación

# 🐝 Posibles Mejoras 
1. Interfaz gráfica utilizando Qt o otra biblioteca
2. Persistencia de datos para guardar resultados entre ejecuciones

# 🐝 Solución de Problemas Comunes
1. El compilador no está instalado [URL pendiente]
2. Visual Studio Code no está instalado [Ir a "Download Visual Studio Code"](https://code.visualstudio.com/download)
2. Las extensiones de Visual Studio Code no están instaladas [[Ir a "Visual Studio Marketplace: C/C++" ](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools]

_Consultar la documentación de C++ y Visual Studio para mayor referencia [https://learn.microsoft.com/es-es/cpp/?view=msvc-170]. Microsoft._

# 🐝 Licencia
Este proyecto es con fines educativos. Se permite su uso y modificación siempre que se cite su origen. Ejemplos de cómo citar este documento:

**Formato APA:**  
De la Torre Fuentes, M. M. (2025). Proyecto Final de Compiladores 1. [https://github.com/kessilanim/FinalProject01]. GitHub.

**Formato MLA:**  
De la Torre Fuentes, Magda Melissa. Proyecto Final de Compiladores 1. GitHub, 2025, [https://github.com/kessilanim/FinalProject01]

**Formato IEEE:**  
M. M. De la Torre Fuentes, "Proyecto Final de Compiladores 1.", GitHub. 2025. [En línea]. Disponible: [https://github.com/kessilanim/FinalProject01]