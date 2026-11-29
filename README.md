# Analisis-estadistico-de-S.-cerevisae
Análisis estadístico en Python (ANOVA de un factor, prueba post hoc de Tukey y t de Student) para evaluar si el tipo de azúcar modifica la producción de CO₂ de la levadura de panadería. Proyecto final de Bioestadística · Licenciatura en Biotecnología · CRM Izúcar de Matamoros · Otoño 2026.
📌 Descripción

La levadura S. cerevisiae fermenta azúcares y libera CO₂. En este trabajo se comparan tres fuentes de carbono:

Tratamiento	Azúcar	Réplicas	Papel en el diseño
T1	Glucosa	5	Sustrato de uso directo
T2	Sacarosa	5	Requiere hidrólisis previa
T3	Lactosa	5	Control negativo

La producción de gas se estimó indirectamente con la circunferencia del globo (cm) colocado en la boca de cada botella tras 120 min de incubación. El análisis se aplicó a dos conjuntos de datos:

Datos hipotéticos: escenario simulado para validar el algoritmo y detectar posibles errores.
Datos experimentales: mediciones reales de las 15 botellas.
❓ Pregunta e hipótesis
H₀: μ glucosa = μ sacarosa = μ lactosa
H₁: al menos dos medias son diferentes
Nivel de significancia: α = 0.05
🔬 Diseño experimental
Diseño unifactorial aleatorio de grupos independientes, n = 15 unidades experimentales.
Por botella (250 mL): 200 mL de agua, 10 g de levadura y 70 g de azúcar.
Medición de la circunferencia del globo en su punto más ancho con cinta métrica.
Muestreo no probabilístico por conveniencia.
📊 Métodos estadísticos
ANOVA de un factor (SC entre/dentro, cuadrados medios, estadístico F, tamaños del efecto η² y ω²).
Supuestos: normalidad de residuos (Shapiro-Wilk, Q-Q plot) y homogeneidad de varianzas (Levene).
Tukey HSD para comparaciones múltiples entre pares.
t de Student (varianzas combinadas) para glucosa vs. sacarosa.
📈 Resultados principales
Indicador	Hipotéticos	Experimentales
F(2, 12)	503.27	18.13
Valor p (ANOVA)	< 0.001	0.0002
η² / ω²	0.988 / 0.985	0.751 / 0.696
Shapiro-Wilk (p)	0.9251	0.5157
Levene (p)	0.6332	0.4346
Glucosa vs. sacarosa (t; p)	5.77; 0.0004	4.93; 0.0012

Hallazgos: en ambos conjuntos la fuente de azúcar tuvo un efecto significativo y la glucosa fue la más productiva. En los datos experimentales, sacarosa y lactosa no difirieron entre sí (Tukey, p = 0.5736) y el control de lactosa mostró producción inesperada de gas, lo que sugiere revisar la pureza del reactivo, la hermeticidad de los globos y la precisión de la medición.
