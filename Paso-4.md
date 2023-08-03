- [Regresar](https://github.com/jumcorrealo/FinancialProjectNequi/wiki)

![Pipeline](https://github.com/jumcorrealo/FinancialProjectNequi/blob/main/Documentation/Pipeline.PNG)


### Pipelines

[Fuentes](https://github.com/jumcorrealo/FinancialProjectNequi/wiki/Fuentes) ---> [EC2 Import](https://github.com/jumcorrealo/FinancialProjectNequi/tree/main/imports) ---> Postgresql RDS ---> [EC2 ETL](https://github.com/jumcorrealo/FinancialProjectNequi/tree/main/ETLs) ---> [Redshift](https://github.com/jumcorrealo/FinancialProjectNequi/blob/main/Documentation/DER.drawio.png)

### Modelos

- [RDS Data Lake](https://github.com/jumcorrealo/FinancialProjectNequi/tree/main/postgresqlScriptsRDS)
- [Redshift](https://github.com/jumcorrealo/FinancialProjectNequi/tree/main/postgresqlScriptsRedshift)

### Control de calidad en Pipeline

- [Logs ETL](https://github.com/jumcorrealo/FinancialProjectNequi/tree/main/ETLs/logETLs)
- [Logs Imports](https://github.com/jumcorrealo/FinancialProjectNequi/tree/main/imports/logimports)
- [Logs Scripts RDS](https://github.com/jumcorrealo/FinancialProjectNequi/tree/main/postgresqlScriptsRDS/logScripts)
- [Logs Scripts Redshift](https://github.com/jumcorrealo/FinancialProjectNequi/tree/main/postgresqlScriptsRedshift)
- [Logs Test](https://github.com/jumcorrealo/FinancialProjectNequi/tree/main/test/logTest)

### Control de calidad en los datos

El modelo tiene llaves PK y FK, además los ETLs se encargan de verificar que los datos estén insertándose correctamente con los tipos de datos necesarios.

### Pruebas de unidad

- [Prueba unitaria con pytest](https://github.com/jumcorrealo/FinancialProjectNequi/blob/main/test/test_unitarysymbols.py)

```css
   pytest test_unitarysymbols.py 
```


- [Prueba unitaria con unittest](https://github.com/jumcorrealo/FinancialProjectNequi/blob/main/test/testConnection.py)

```css
   python3 -m unittest testConnection.py
```

### Comprobaciones de fuente o conteo

### Diccionario de datos

- [Diccionario de datos Redshift](https://github.com/jumcorrealo/FinancialProjectNequi/blob/main/Documentation/DiccionarioDatosRedshift)
- [Query para el diccionario de datos](https://github.com/jumcorrealo/FinancialProjectNequi/blob/main/Documentation/DiccionarioDatos.ipynb)

### Criterios de reproducibilidad