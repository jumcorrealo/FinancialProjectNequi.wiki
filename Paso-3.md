- [Regresar](https://github.com/jumcorrealo/FinancialProjectNequi/wiki)

### Modelo de datos

El siguiente modelo es un híbrido entre Relacional y Dimensional. El modelo Relacional fue planteado en tbTradingHistoric para optimizar el espacio utilizado en esta tabla, ya que tiene casi 1 millón de registros; El modelo Dimensional fue planteado para tbTickers para optimizar procesos de consulta en herramientas de visualización.

![Diagrama de flujo](https://github.com/jumcorrealo/FinancialProjectNequi/blob/main/Documentation/DER.drawio.png)

### Arquitectura
![AWS Arquitectura](https://github.com/jumcorrealo/FinancialProjectNequi/blob/main/Documentation/Arquitectura.PNG)
### Justificación de tecnologías

1. Fuentes:
- Yahoo Finance es una fuente conocida y confiable para la extracción de datos financieros


### Frecuencia de actualización

Se plantea una frecuencia diaria de actualización en la tabla tbTradingHistoric desde la API, ya que los datos de trading se actualizan al cierre de bolsa.


- [Regresar](https://github.com/jumcorrealo/FinancialProjectNequi/wiki)