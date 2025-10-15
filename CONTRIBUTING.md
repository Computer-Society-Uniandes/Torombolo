# Guía de Contribución - Torombolo

¡Gracias por tu interés en contribuir a Torombolo! Este documento proporciona pautas para contribuir al proyecto.

## 🌟 Código de Conducta

Al participar en este proyecto, te comprometes a mantener un ambiente respetuoso y colaborativo. Esperamos que todos los contribuidores:

- Sean respetuosos y considerados
- Acepten críticas constructivas
- Se enfoquen en lo que es mejor para la comunidad
- Muestren empatía hacia otros miembros

## 🚀 Cómo Contribuir

### Reportar Bugs

Si encuentras un bug, por favor crea un issue incluyendo:

- **Descripción clara** del problema
- **Pasos para reproducir** el bug
- **Comportamiento esperado** vs comportamiento actual
- **Screenshots** si es aplicable
- **Entorno** (OS, versión de Python, etc.)

### Sugerir Mejoras

Para sugerir nuevas características:

1. Verifica que no exista un issue similar
2. Crea un nuevo issue describiendo:
   - La funcionalidad propuesta
   - Por qué sería útil
   - Posible implementación

### Pull Requests

1. **Fork** el repositorio
2. **Crea una rama** desde `main`:
   ```bash
   git checkout -b feature/nombre-descriptivo
   ```
3. **Realiza tus cambios** siguiendo las guías de estilo
4. **Commit** tus cambios:
   ```bash
   git commit -m "feat: descripción clara del cambio"
   ```
5. **Push** a tu fork:
   ```bash
   git push origin feature/nombre-descriptivo
   ```
6. **Abre un Pull Request** con:
   - Título descriptivo
   - Descripción detallada de los cambios
   - Referencias a issues relacionados

## 📝 Guías de Estilo

### Código Python

- Sigue [PEP 8](https://www.python.org/dev/peps/pep-0008/)
- Usa nombres descriptivos para variables y funciones
- Incluye docstrings para funciones y clases
- Mantén las líneas bajo 100 caracteres
- Usa type hints cuando sea posible

Ejemplo:
```python
def calcular_precision(y_true: np.ndarray, y_pred: np.ndarray) -> float:
    """
    Calcula la precisión de las predicciones.
    
    Args:
        y_true: Etiquetas verdaderas
        y_pred: Predicciones del modelo
        
    Returns:
        Precisión como float entre 0 y 1
    """
    return np.mean(y_true == y_pred)
```

### Notebooks Jupyter

- Incluye markdown explicativo entre celdas de código
- Usa títulos y subtítulos apropiados
- Incluye visualizaciones cuando sea relevante
- Limpia outputs antes de commit (excepto visualizaciones importantes)
- Asegúrate de que el notebook se ejecute de principio a fin

### Documentación

- Escribe en español claro y conciso
- Usa ejemplos cuando sea posible
- Incluye referencias a papers o recursos relevantes
- Mantén consistencia con el estilo existente

### Commits

Usa [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` Nueva característica
- `fix:` Corrección de bug
- `docs:` Cambios en documentación
- `style:` Cambios de formato (no afectan el código)
- `refactor:` Refactorización de código
- `test:` Agregar o modificar tests
- `chore:` Tareas de mantenimiento

Ejemplos:
```
feat: agregar implementación de Random Forest
fix: corregir cálculo de gradiente en regresión logística
docs: actualizar README con instrucciones de instalación
```

## 🧪 Testing

- Asegúrate de que tu código funcione correctamente
- Prueba con diferentes datasets cuando sea aplicable
- Verifica que los notebooks se ejecuten sin errores
- Considera edge cases

## 📚 Áreas de Contribución

### Algoritmos

Implementaciones que buscamos:
- Random Forest
- Gradient Boosting
- Redes Neuronales Convolucionales
- Redes Neuronales Recurrentes
- Algoritmos de clustering adicionales

### Preprocesamiento

- Técnicas de normalización
- Feature engineering
- Manejo de datos desbalanceados
- Procesamiento de texto

### Visualizaciones

- Gráficos interactivos
- Visualización de fronteras de decisión
- Análisis de resultados

### Documentación

- Traducción de comentarios
- Mejora de explicaciones
- Tutoriales adicionales
- Videos explicativos

## 🎓 Recursos para Contribuidores

### Aprendizaje

- [Curso de Machine Learning de Andrew Ng](https://www.coursera.org/learn/machine-learning)
- [Deep Learning Book](https://www.deeplearningbook.org/)
- [Scikit-learn Documentation](https://scikit-learn.org/)

### Herramientas

- [Jupyter Notebook](https://jupyter.org/)
- [NumPy Documentation](https://numpy.org/doc/)
- [Matplotlib Documentation](https://matplotlib.org/)

## 💬 Comunicación

### Canales

- **Issues**: Para bugs y sugerencias
- **Pull Requests**: Para contribuciones de código
- **Discord**: Para discusiones generales
- **Email**: ai-group@csociety.uniandes.edu.co

### Reuniones

AI Group realiza reuniones regulares. Contacta al equipo para más información.

## 🏆 Reconocimiento

Todos los contribuidores serán:
- Listados en el README
- Mencionados en releases
- Reconocidos en presentaciones del proyecto

## ❓ Preguntas

Si tienes preguntas:

1. Revisa la documentación existente
2. Busca en issues cerrados
3. Pregunta en Discord
4. Crea un nuevo issue con la etiqueta "question"

## 📄 Licencia

Al contribuir, aceptas que tus contribuciones serán licenciadas bajo la misma licencia MIT del proyecto.

---

## 🙏 Agradecimientos

Gracias por contribuir a Torombolo y ayudar a democratizar el acceso a educación de calidad en Machine Learning!

**AI Group - Computer Society Uniandes**  
*Construyendo el futuro de la IA en Colombia*
