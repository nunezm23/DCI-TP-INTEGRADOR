# Módulo ADS1263

Trabajo práctico integrador de Diseño de Circuitos Impresos, **CESE DCI26A**. Modalidad **Réplica**. Autor **Marcos Núñez**. PCB Rev. 1.0.

Módulo autónomo de adquisición analógica de 32 bits basado en el [Waveshare High-Precision AD HAT](doc/propuesta/README.md). La interfaz HAT se adaptó a una cabecera SPI de 2 × 5 para el STM32MP157D-DK1. Se conservaron diez entradas analógicas, cinco filtros RC diferenciales y el acceso a AINCOM. El reloj externo utiliza un cristal de 7,3728 MHz.

| Característica | Especificación |
|---|---|
| Alimentación | 5 V nominales por J6.10. R7 conecta VIN a AVDD. U2 genera VCC de 3,3 V. |
| Conexiones | J1–J5 para entradas analógicas. J6 para SPI, DRDY y RESET. J7 expone VCC y GND. |
| PCB | 70 × 50 mm, FR4 de 1,60 mm, dos capas de 35 µm, ENIG. |
| Montaje | Componentes SMD y pasantes en la cara superior, serigrafía frontal, cuatro agujeros M3 y tres fiduciales. |

Se concentró el ruteo en F.Cu y se mantuvo un plano GND continuo en B.Cu. Se seleccionaron pasivos 0805 para facilitar el montaje y el retrabajo. Las pistas de alimentación alcanzan 0,50 mm y los escapes de paso fino utilizan 0,20 mm.

## Archivos del proyecto

- [Proyecto KiCad](pcb/ADS1263_Waveshare/ADS1263_Waveshare.kicad_pro). La apertura se realiza desde el administrador de KiCad 10.0.8. Las [bibliotecas](pcb/libraries/) y los [modelos STEP](pcb/models/) se resuelven desde el repositorio.
- [Checklist DCI26A](doc/checklist/DCI26A-Checklist.xlsx), [referencia de la propuesta](doc/propuesta/README.md) y [hojas de datos oficiales](info/README.md).
- [Verificación del diseño](FINAL_PROJECT_REPORT.md), con resultados de ERC y DRC, portabilidad y balance de cobre.

Se obtuvieron cero errores y advertencias en ERC y DRC, cero conexiones pendientes y cero diferencias de paridad. El funcionamiento con el STM32MP157D-DK1, el ajuste de los conectores y el desempeño analógico requieren pruebas sobre una placa fabricada. La resolución nominal del ADC no equivale a la resolución efectiva del módulo.

El diseño propio se licencia bajo [CERN-OHL-P-2.0](LICENSE). Los materiales y [modelos de terceros](pcb/models/AVISOS-MODELOS.md) conservan sus atribuciones y condiciones.
