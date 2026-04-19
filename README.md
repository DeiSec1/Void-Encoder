# Void-Encoder GUI 🌑

**Void-Encoder** es una estación de trabajo de ofuscación de shellcode desarrollada en C++. A diferencia de los encoders tradicionales de línea de comandos, este proyecto integra una interfaz gráfica (GUI) minimalista diseñada para automatizar el flujo de trabajo de evasión de firmas.

## 🚀 Funcionalidades Principales
* **Carga Visual:** Interfaz para seleccionar archivos `.bin` de forma intuitiva.
* **Motor XOR Dinámico:** Cifrado bit a bit en tiempo real con llaves personalizables.
* **Compilación Automatizada:** Generación de cargadores (stubs) listos para desplegar.
* **Look & Feel:** Estética oscura diseñada para entornos de Red Team.

## 🛠️ Cómo se usa (Uso General)
1. **Lanzar Void-Encoder:** Ejecuta el binario de la interfaz.
2. **Seleccionar Payload:** Haz clic en "Upload" y selecciona tu shellcode (ej: de Sliver o MSFVenom).
3. **Configurar Llave:** Ingresa una llave hexadecimal o deja que el sistema genere una aleatoria.
4. **Ofuscar:** Presiona "Obfuscate". El programa generará un archivo `encrypted_payload.h` y compilará el `loader.exe` automáticamente.

## 🏗️ Arquitectura del Proyecto
El software separa la **Lógica de Cifrado** de la **Interfaz de Usuario**, permitiendo que el motor de ofuscación sea escalable a técnicas más avanzadas (AES, IPv4 Fuscation, etc.).
