# RappiPlus_Desempeno_OportunidadesDeMejora

RappiPlus es un servicio de suscripción dentro del ecosistema de Rappi diseñado para aumentar la frecuencia de compra y el valor generado por usuario, por lo que el equipo de negocio no tiene claro si el servicio está cumpliendo su objetivo.

Objetivo del proyecto: realizar un análisis que permitirá entender el desempeño del servicio y detectar oportunidades concretas de mejora, busca responder las siguientes preguntas:
¿Los usuarios realmente compran más?
¿El modelo está generando ganancias?
¿Se están perdiendo oportunidades en el proceso de compra?

Para responder estas preguntas, se trabajó con datos de pedidos, catálogo y marketing.
Datasets utilizados: 
- rappiplus_orders_raw.csv → información de pedidos, precios, descuentos y revenue
- appiplus_catalog.csv → costos de productos, categorías y proveedores
- rappiplus_marketing_spend.csv → inversión en marketing por canal y país
- events / users / user_activity (SQL) → comportamiento del usuario dentro de la plataforma
- experiment_checkout_ui.csv → resultados de un experimento A/B en el checkout

Etapas del análisis realizadas:
- Paso 1: Preparación y calidad de datos con Python
- Paso 2: Análisis de rentabilidad del negocio con Python
- Paso 3: Análisis del funnel de conversión con SQL
- Paso 4: Análisis de retención por cohortes con SQL
- Paso 5: Evaluación de impacto (experimentación A/B) con Python
- Paso 6: Construcción del dashboard y comunicación de insights

Acceso al notebook en el enlace a google colab: https://colab.research.google.com/drive/1w2iCV_1dFYSUG-OyuD0ueuKuUioo0kR6?usp=sharing
