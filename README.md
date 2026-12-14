# 📉 Proyecto 3 - ¿Se va o se queda el cliente?

**Proyecto:** Predicción de abandono de clientes (Churn)

## 📋 ¿Qué hace este proyecto?

Predice si un cliente va a cancelar su suscripción el mes que viene. Es como lo que hace Netflix o Spotify para saber a quién tiene que retener.

## 📊 Datos

- **300 clientes**
- Variables: meses como cliente, horas que ve a la semana, precio del plan, problemas con soporte
- **170 de 300 clientes se van** (56,6%)

## 🤖 Modelo

Usé **Random Forest Classifier** con 100 árboles.
Esto no predice un número, predice un SÍ o un NO. Eso se llama Clasificación.

**Resultados del modelo:**
- **Precisión (Accuracy):** 1.0 (100%)
- Precision, Recall y F1-score: 1.00 en los dos grupos

## 💡 Ejemplo real

Un cliente con **3 meses, 2 horas a la semana, plan de 18€ y 4 problemas de soporte**...

### **Resultado: [1] = SÍ, SE VA**

## 🛠️ Herramientas

- Python
- Pandas
- Scikit-learn
- Google Colab

## ✅ Conclusión

Los clientes que se van son los que llevan poco tiempo, ven poco contenido y tienen muchos problemas con soporte. Si una empresa detecta eso a tiempo, puede ofrecerle un descuento y que no se vaya.
Nota: El 100% es porque el ejemplo es pequeño, con 300 clientes. En un proyecto real con más datos, el resultado sería un poco más bajo, pero igual de útil.

---<img width="880" height="550" alt="conclusion_churn_animado" src="https://github.com/user-attachments/assets/281547eb-e9f3-4273-aa8a-90ba47411b9b" />

Autor: Iván Martín - Científico de Datos
