### Repositorio de grafico de pruebas:
https://github.com/apbonillab/EntregaTaller3/tree/master/monitoreo

### Gráfica comparativa

## Cypress E2E
![cypress](https://github.com/apbonillab/EntregaTaller3/blob/master/monitoreo/E2E_Cypress/monitoreo_18.png)

## Cypress Headless
![headless](https://github.com/apbonillab/EntregaTaller3/blob/master/monitoreo/Headles_Cypress/monitoreo_9.png)
![cyp](https://github.com/apbonillab/EntregaTaller3/blob/master/monitoreo/Headles_Cypress/monitoreo_terminal_18.png)

## Protractor E2E
![PROTRACTOR](https://github.com/apbonillab/EntregaTaller3/blob/master/monitoreo/E2E_Protractor/monitoreo_15.png)

## Protractor Headless
![proheadless](https://github.com/apbonillab/EntregaTaller3/blob/master/monitoreo/Headless_Protractor/monitoreo_18.png)

En las graficas se puede observar el comportamiento respecto a los frameworks, ya que a pesar de ser headless los dos, los tiempos registrados, consumo de recursos es mas bajo para Protractor.

### ¿Qué tantos recursos se pueden ahorrar ejecutando las pruebas de manera headless?
Los recursos que se ahorran son a nivel de consumo de CPU y RAM, ya que al no implementarse una interfaz grafica los tiempos de respuesta aumentan, y el consumo de recursos disminuye aproximadamente un 20%.

### ¿En qué casos cree que valdría la pena ejecutar sus pruebas de esta forma?
Para realizar regresiones, para extraer datos, cuando los cambios son mínimos y no requiere validación de componentes de diseño, la prueba esta centrada en funcionalidad y eventos.