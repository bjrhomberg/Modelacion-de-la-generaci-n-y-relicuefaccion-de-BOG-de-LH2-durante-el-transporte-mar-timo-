# Modelación de la generación y relicuefacción de BOG de hidrógeno líquido durante el transporte marítimo

## 1. Tecnología e impacto en la transición energética

### 1.1. Contexto y problemática del almacenamiento

El hidrógeno verde permite aprovechar los recursos renovables de distintas regiones y transportar energía hacia zonas de consumo. Para su exportación a grandes distancias, una alternativa es el transporte marítimo de hidrógeno líquido (LH2). Sin embargo, los requerimientos energéticos de la licuefacción y las pérdidas durante el almacenamiento representan desafíos para su viabilidad económica [1]. En Chile, según el reporte del Ministerio de Energía de marzo de 2026, los proyectos HNH Energy e H2 Magallanes consideran una producción máxima conjunta superior a 1,1 millones de toneladas de H2 al año de forma aproximada [2]. 
A presión atmosférica, el LH2 se almacena a temperaturas cercanas a 20 K (−253 °C). Debido a la diferencia de temperatura con el ambiente, existe una transferencia de calor hacia el interior del tanque que genera evaporación del líquido, dando origen al boil-off gas (BOG). Si el tanque permanece cerrado, esta generación de vapor puede aumentar su presión interna. La tasa de evaporación (BOR) depende, entre otros factores, de la relación superficie/volumen y del aislamiento térmico. Al Ghafri et al. reportan valores del orden de 0,4% y 0,06% diario para tanques de 50 y 20.000 m3, respectivamente [3].
La recuperación del BOG es especialmente relevante debido al consumo energético asociado a la licuefacción. Según Zhang et al., este proceso requiere en promedio 13,8 kWh/kg de LH2 [4]. Considerando que el consumo eléctrico mensual promedio de un hogar chileno fue de 193 kWh en 2022 [5], la energía necesaria para licuar un kilogramo de hidrógeno equivale aproximadamente a 2,2 días de consumo eléctrico de un hogar chileno. Por lo tanto, recuperar el BOG permite conservar parte del hidrógeno que de otra forma podría perderse, junto con el valor asociado a su producción y licuefacción. Sin embargo, la recuperación también requiere energía, por lo que es necesario evaluar su consumo específico.
A nivel industrial, Kawasaki reportó un BOR de 0,3% diario en el tanque marítimo del SUISO FRONTIER y de 0,06% en el tanque terrestre Hy touch Kobe [6]. Estos resultados muestran la importancia del aislamiento y de la gestión del BOG en aplicaciones reales de almacenamiento y transporte.

### 1.2. Estrategias de manejo del BOG y ciclo Claude

Para gestionar el BOG existen tres estrategias principales, las cuales son evitar pérdidas mediante refrigeración activa (zero boil-off), recuperar el gas mediante compresión o relicuarlo para reincorporarlo a los tanques de LH2 [7]. En este último caso, se debe retirar suficiente calor para condensar el hidrógeno. Entre las tecnologías que permiten generar el enfriamiento necesario se encuentran los ciclos Linde–Hampson, Claude y Brayton inverso, los cuales se diferencian principalmente en la forma de generar la refrigeración criogénica [4].
Se decidió utilizar el ciclo Claude simple presentado por Zhang [4], que combina la expansión con producción de trabajo y la expansión Joule–Thomson, donde una fracción se dirige al turboexpansor para generar enfriamiento, mientras el resto continúa hacia la válvula Joule–Thomson. Posteriormente, un separador gas–líquido permite recuperar el LH2 y recircular el gas no condensado. La elección se basó en el esquema de Zhang et al. y en el estudio de Omori et al., donde el Claude presentó el menor consumo específico de energía (SEC) entre los ciclos comparados, con 16,47 kWh/kg de LH2 a 78 bar [9]. 

## 2. Brecha identificada y modificaciones realizadas

### 2.1. Brecha y delimitación del proyecto

En la literatura existen distintos enfoques para estudiar la recuperación del BOG. Omori et al. comparan el desempeño energético de distintos ciclos de licuefacción en función de la presión de operación [9]. Por otra parte, Choi et al. [10] estudian la relicuefacción parcial del BOG, destinando la fracción restante a la generación eléctrica, mientras que Kim et al. analizan su relicuefacción mediante un ciclo Claude y su aprovechamiento como combustible a bordo, considerando un BOR fijo de 0,2% volumétrico diario [11].
Si bien estos estudios permiten evaluar distintas alternativas de recuperación del BOG y sus requerimientos energéticos, su enfoque principal no corresponde a la modelación de su generación en función de las características geométricas, térmicas y operacionales del tanque. Por lo tanto, para este trabajo se decidió estudiar tanto la generación del BOG mediante CryoEvap como su posterior relicuefacción mediante un ciclo Claude simple en DWSIM.
Inicialmente se buscó utilizar los resultados obtenidos mediante CryoEvap como condiciones de alimentación del ciclo modelado en DWSIM. Sin embargo, debido a dificultades de convergencia al modificar las condiciones de alimentación, no se logró completar el acoplamiento de ambos modelos. Por esta razón, se decidió estudiar ambos sistemas de forma independiente, conservando para el ciclo Claude las condiciones de alimentación propuestas por Kim et al. [11]. Cabe destacar que la falta de convergencia de la simulación no implica necesariamente que el acoplamiento sea termodinámicamente inviable.

### 2.2. Modificación del modelo de almacenamiento

Para modelar la generación de BOG se utilizó CryoEvap, desarrollado por Huerta y Vesovic para simular la evaporación isobárica de líquidos criogénicos. Como caso base se seleccionó el notebook S1_LH2_mid.ipynb, correspondiente a un tanque cilíndrico vertical de 2.033 m3 [12][13]. Para el caso nuevo se tomó como referencia el diseño de Wang et al., que considera un buque de 160.000 m3 compuesto por cuatro tanques esféricos de 40.000 m3, con aislamiento de espuma de poliuretano de 0,75 m de espesor [1].
Para adaptar uno de estos tanques al modelo base de CryoEvap, se definió una geometría cilíndrica equivalente que conserva el volumen y el radio interior de la esfera. Se consideró un llenado inicial de 95%, una presión absoluta de 101 kPa, una temperatura ambiente de 298 K y parahidrógeno como fluido [1]. Además, se incorporó el cálculo de la conductividad térmica efectiva del poliuretano a partir de una correlación del NIST, siguiendo la selección de propiedades descrita por Wang et al [14][15]. Con esto se determinaron los coeficientes de transferencia de calor lateral y el aporte térmico por la base, suponiendo que domina la resistencia del aislamiento y que el techo es adiabático. Las modificaciones se realizaron en el notebook, manteniendo el método numérico interno de CryoEvap.

### 2.3. Desarrollo del ciclo de relicuefacción en DWSIM

Como se menciono previamente, se modeló en DWSIM un ciclo Claude simple basado en el esquema de Zhang et al [4]. Se incorporaron cuatro etapas de compresión, considerando una razón máxima de compresión de 3 por etapa según lo propuesto por Kim et al. [11], con enfriamiento intermedio (con el objetivo de reducir el trabajo de compresión), tres intercambiadores criogénicos, un divisor de flujo, un turboexpansor, una válvula Joule–Thomson, un separador gas–líquido y recirculaciones. Se utilizó una presión máxima de 78 bar y una división de flujo del 65% hacia el expansor, según los parámetros del estudio de Omori et al [9]. Como alimentación se consideraron 937,5 kg/h (22.5 t/d) de BOG a 55,55 K y 1,1 bar absolutos, correspondientes al caso marítimo de Kim et al., de 162.000 m3 y un BOR volumétrico de 0,2 % diario [11]. El objetivo de este modelo es estimar el SEC de la relicuefacción bajo dichas condiciones y realizar un análisis de sensibilidad para evaluar el efecto de las variaciones del caudal de BOG y de la presión de operación sobre el consumo específico de energía (SEC).


## Referencias

[1] Wang, J.; Alkhaledi, A. N. F. N. R.; Hughes, T. J.; Webley, P. A. Technoeconomic Investigation of Optimal Storage Pressure and Boil-off Gas Utilisation in Large Liquid Hydrogen Carriers. Appl. Energy 2025, 384, 125356. https://doi.org/10.1016/j.apenergy.2025.125356

[2] Ministerio de Energía de Chile. Reporte de Proyectos Energéticos: Marzo 2026. 2026, p 22. https://energia.gob.cl/sites/default/files/documentos/reporte_de_proyectos_-_marzo_2026.pdf

[3] Al Ghafri, S. Z. S.; Swanger, A.; Jusko, V.; Siahvashi, A.; Perez, F.; Johns, M. L.; May, E. F. Modelling of Liquid Hydrogen Boil-Off. Energies 2022, 15, 1149. https://doi.org/10.3390/en15031149

[4] Zhang, T.; Uratani, J.; Huang, Y.; Xu, L.; Griffiths, S.; Ding, Y. Hydrogen Liquefaction and Storage: Recent Progress and Perspectives. Renew. Sustain. Energy Rev. 2023, 176, 113204. https://doi.org/10.1016/j.rser.2023.113204

[5] Ministerio de Energía de Chile. Informe Discusión Mesa Técnica Asesora Ley N° 21.667: Modifica Diversos Cuerpos Legales, en Materia de Estabilización Tarifaria; Gobierno de Chile: Santiago, Chile, 2024; pp 89–90. https://energia.gob.cl/sites/default/files/documentos/informe_mesa_tecnica_tarifas.pdf

[6] Kawasaki Heavy Industries, Ltd. Kawasaki Proves Excellent Thermal-insulation Performance for Liquefied Hydrogen Storage Tanks. 2023, December 11. https://global.kawasaki.com/en/corp/newsroom/news/detail/?f=20231211_8742 

[7] Morales-Ospino, R.; Celzard, A.; Fierro, V. Strategies to Recover and Minimize Boil-off Losses during Liquid Hydrogen Storage. Renew. Sustain. Energy Rev. 2023, 182, 113360. https://doi.org/10.1016/j.rser.2023.113360

[8] Aziz, M. Liquid Hydrogen: A Review on Liquefaction, Storage, Transportation, and Safety. Energies 2021, 14, 5917. https://doi.org/10.3390/en14185917

[9] Omori, K. M.; Mazon-Cartagena, R.; Fernández-Torres, M. J.; Caballero, J. A.; Ravagnani, M. A. S. S.; Pavão, L. V.; Costa, C. B. B. Sensitivity Analysis in Simple Cycles for Hydrogen Liquefaction. Processes 2025, 13, 3076. https://doi.org/10.3390/pr13103076

[10] Choi, M.; Jung, W.; Lee, S.; Joung, T.; Chang, D. Thermal Efficiency and Economics of a Boil-Off Hydrogen Re-Liquefaction System Considering the Energy Efficiency Design Index for Liquid Hydrogen Carriers. Energies 2021, 14, 4566. https://doi.org/10.3390/en14154566

[11] Kim, D.; Traedal, S.; Berstad, D.; Nekså, P.; Yum, K. K. Hydrogen Re-liquefaction Process for Boil-off Gas Handling on a Large-scale Liquid Hydrogen Carrier. In Proceedings of the 17th IIR International Conference, Cryogenics 2023, Dresden, Germany, April 25–28; 2023, Paper 132. https://nva.sikt.no/registration/0198cc7b3671-231236fd-47a4-4220-8bfa-9ca5a2c9c630

[12] Huerta, F.; Vesovic, V. CryoEvap: An Open-source Software to Simulate the Evaporation of Cryogenic Liquids in Vertically Orientated Storage Tanks. SoftwareX 2025, 30, 102099. https://doi.org/10.1016/j.softx.2025.102099

[13] Huerta, F. CryoEvap-v1; GitHub Repository, Notebook S1_LH2_mid.ipynb. https://github.com/felipehuerta17/CryoEvap-v1

[14] Wang, J.; Webley, P. A.; Hughes, T. J. Thermodynamic Modelling of Low Fill Levels in Cryogenic Storage Tanks for Application to Liquid Hydrogen Maritime Transport. Appl. Therm. Eng. 2024, 256, 124054. https://doi.org/10.1016/j.applthermaleng.2024.124054

[15] National Institute of Standards and Technology. Cryogenic Material Properties: Polyurethane. https://trc.nist.gov/cryogenics/materials/Polyurethane/polyurethanerev.html 


