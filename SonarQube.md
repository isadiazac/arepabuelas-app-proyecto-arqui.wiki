# **¿Qué significa el dashboard de SonarQube?**

Este fue el resultado:

### **Security: A (0 issues)**

Elbackend **no tiene vulnerabilidades detectadas** por SAST.

### **Reliability: B (4 bugs)**

Son pequeños “bugs potenciales” → normalmente cosas como:

* lógica duplicada
* variables no usadas
* retornos inesperados
* errores de asíncronía

### **Maintainability: A (29 code smells)**

No afecta la funcionalidad; son recomendaciones como:

* eliminar imports sin usar
* simplificar condiciones
* mejorar nombres
* remover código muerto

Es decir que pequeños arreglos normales

### **Hotspots Reviewed: E (0%)**

Sonar pide revisar manualmente partes sensibles (cryptografía, logs, JWT, password hashing).
Son “puntos de revisión”.

### **Coverage: 80%**

SonarQube **detectó la cobertura de Jest**, con *coverage reports*.

[Captura de pantalla 2025-11-17 170618.png](https://github.com/isadiazac/arepabuelas-app-proyecto-arqui/blob/main/images/Captura%20de%20pantalla%202025-11-17%20170618.png)

[Captura de pantalla 2025-11-17 170643.png](https://github.com/isadiazac/arepabuelas-app-proyecto-arqui/blob/main/images/Captura%20de%20pantalla%202025-11-17%20170643.png)

[Captura de pantalla 2025-11-17 171304.png](https://github.com/isadiazac/arepabuelas-app-proyecto-arqui/blob/main/images/Captura%20de%20pantalla%202025-11-17%20171304.png)