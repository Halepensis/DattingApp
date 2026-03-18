# DattingApp

Una aplicación de citas moderna y de alto rendimiento, diseñada para conectar usuarios mediante geolocalización precisa, emparejamientos inteligentes y mensajería en tiempo real.

---

## Características Principales

- **Geolocalización Precisa**: Uso de `GeoDjango` y `PostGIS` para consultas espaciales optimizadas.
- **Emparejamientos Dinámicos**: Filtros personalizados por edad, género y distancia.
- **Mensajería en Tiempo Real**: Comunicación instantánea basada en `WebSockets`.
- **Arquitectura Escalable**: Backend en Django REST Framework y Frontend en Angular.
- **Contenedorizado**: Despliegue sencillo con Docker.

---

## 🛠 Tecnologías Utilizadas

| Componente          | Tecnología                                             |
| :------------------ | :----------------------------------------------------- |
| **Backend**         | Python, Django, Django REST Framework, Django Channels |
| **Frontend**        | TypeScript, Angular                                    |
| **Base de Datos**   | PostgreSQL, PostGIS                                    |
| **Infraestructura** | Docker, Docker Compose                                 |

---

## ⚙️ Configuración y Ejecución (Local)

### Requisitos previos

- [Docker](https://www.docker.com/) instalado.
- [Docker Compose](https://docs.docker.com/compose/) instalado.

### Pasos para levantar el proyecto

1. **Clonar el repositorio:**

   ```bash
   git clone https://github.com/tu-usuario/DattingApp.git
   cd DattingApp
   ```

2. **Ejecutar el proyecto con Docker Compose:**
   ```bash
   docker-compose up --build
   ```

La aplicación estará disponible en `http://localhost` (o el puerto configurado).

---

## 📦 Estructura del Proyecto

```text
DattingApp/
├── backend/    # API REST y lógica de negocio (Django)
├── frontend/   # Interfaz de usuario (Angular)
└── docker-compose.yml
```

---

## 📝 Licencia

Este proyecto está bajo la licencia MIT. Consulta el archivo `LICENSE` para más detalles.
