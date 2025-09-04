# Tu Marca - Community Management & Diseño Web

Una página web moderna y responsiva para servicios de community management, diseño web y SEO, construida con HTML5, CSS3 y JavaScript vanilla.

## 🎨 Características

- **Diseño Responsivo**: Optimizado para dispositivos móviles, tablets y desktop
- **Paleta de Colores Retro-Pop**: Combinación única de cream, dark-blue, teal, orange y magenta
- **Interfaz Moderna**: Navegación intuitiva con menú hamburguesa para móviles
- **Optimización SEO**: Meta tags, Open Graph y estructura semántica
- **Performance**: CSS normalizado y código optimizado
- **Accesibilidad**: Enlaces con aria-labels y estructura semántica

## 🛠️ Tecnologías Utilizadas

- **HTML5**: Estructura semántica y accesible
- **CSS3**: Estilos modernos con CSS Grid, Flexbox y animaciones
- **JavaScript ES6**: Funcionalidades interactivas (menú móvil, filtros, smooth scroll)
- **Font Awesome**: Iconografía
- **Google Fonts**: Tipografía Montserrat

## 📁 Estructura del Proyecto

```
web/
├── css/
│   ├── normalize.css      # Reset CSS
│   └── styles.css         # Estilos principales
├── src/
│   ├── logo.png          # Logo de la marca
│   ├── icons/            # Iconos personalizados
│   └── images/           # Imágenes del sitio
│       ├── portfolio/    # Imágenes del portfolio
│       └── services/     # Imágenes de servicios
├── index.html            # Página principal
├── portfolio.html        # Página de portfolio
├── servicios.html        # Página de servicios
├── contacto.html         # Página de contacto
├── document.js           # JavaScript principal
└── README.md            # Documentación
```

## 🚀 Instalación y Uso

### Clonar el Repositorio

```bash
git clone https://github.com/tu-usuario/tu-marca-web.git
cd tu-marca-web
```

### Configuración Local

1. No requiere instalación de dependencias
2. Abre `index.html` en tu navegador web
3. O usa un servidor local:

```bash
# Con Python 3
python -m http.server 8000

# Con Node.js (http-server)
npx http-server

# Con PHP
php -S localhost:8000
```

### Personalización

#### Cambiar Colores

Modifica las variables CSS en `css/styles.css`:

```css
:root {
    --cream: #faf0dc;
    --dark-blue: #002a4a;
    --teal: #06a8b0;
    --orange: #f9a018;
    --magenta: #d7034d;
    /* Personaliza estos valores */
}
```

#### Agregar Logo

1. Coloca tu logo en `src/logo.png`
2. Ajusta el tamaño en CSS si es necesario:

```css
.logo img {
    height: 40px; /* Ajusta según necesites */
    width: auto;
    max-width: 150px;
}
```

#### Actualizar Contenido

- **Información de contacto**: Modifica `contacto.html`
- **Servicios**: Edita `servicios.html`
- **Portfolio**: Actualiza `portfolio.html`
- **Meta tags**: Cambia títulos y descripciones en cada HTML

## 📱 Páginas Incluidas

### 🏠 Inicio (index.html)
- Hero section con call-to-action
- Resumen de servicios
- Testimonios de clientes
- Llamada a la acción final

### 💼 Portfolio (portfolio.html)
- Filtros por categoría
- Grid responsivo de proyectos
- Hover effects y animaciones

### 🛠️ Servicios (servicios.html)
- Detalle de cada servicio
- Proceso de trabajo paso a paso
- Características y beneficios

### 📞 Contacto (contacto.html)
- Formulario de contacto funcional
- Información de contacto
- Mapa de ubicación
- Enlaces a redes sociales

## 🎯 Funcionalidades JavaScript

- **Menú Móvil**: Navegación hamburguesa responsiva
- **Scroll Effects**: Header con transparencia al hacer scroll
- **Filtros Portfolio**: Sistema de filtrado dinámico
- **Smooth Scroll**: Navegación suave entre secciones
- **Validación Forms**: Validación básica de formularios

## 🌟 Características de Diseño

### Paleta de Colores
- **Cream (#faf0dc)**: Fondo base
- **Dark Blue (#002a4a)**: Textos principales
- **Teal (#06a8b0)**: Detalles y enlaces
- **Orange (#f9a018)**: Bordes y elementos destacados
- **Magenta (#d7034d)**: Títulos y encabezados

### Tipografía
- **Montserrat**: Fuente principal (400, 500, 700)
- Jerarquía clara de títulos
- Excelente legibilidad en todos los dispositivos

## 📊 SEO y Performance

- ✅ Meta descriptions únicas por página
- ✅ Open Graph tags para redes sociales
- ✅ Estructura semántica HTML5
- ✅ Imágenes optimizadas
- ✅ CSS minificado y organizado
- ✅ JavaScript sin dependencias externas

## 🔧 Personalización Avanzada

### Agregar Nuevas Secciones

1. Crea la estructura HTML
2. Agrega los estilos en `css/styles.css`
3. Implementa funcionalidad en `document.js` si es necesario

### Integrar Backend

Para hacer funcional el formulario de contacto:

```javascript
// Ejemplo con fetch API
document.getElementById('contactForm').addEventListener('submit', async function(e) {
    e.preventDefault();
    
    const formData = new FormData(this);
    
    try {
        const response = await fetch('/api/contact', {
            method: 'POST',
            body: formData
        });
        
        if (response.ok) {
            alert('¡Mensaje enviado exitosamente!');
            this.reset();
        }
    } catch (error) {
        console.error('Error:', error);
    }
});
```

## 🌐 Compatibilidad

- ✅ Chrome/Chromium 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+
- ✅ Dispositivos móviles iOS y Android

## 📝 Tareas Pendientes

- [ ] Integración con CMS
- [ ] Sistema de blog
- [ ] Optimización de imágenes WebP
- [ ] PWA (Progressive Web App)
- [ ] Analytics integration
- [ ] Lazy loading de imágenes

## 🤝 Contribuir

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para detalles.

## 👨‍💻 Autor

**Tu Nombre**
- GitHub: [@tu-usuario](https://github.com/tu-usuario)
- LinkedIn: [Tu Perfil](https://linkedin.com/in/tu-perfil)
- Email: tu-email@ejemplo.com

## 🙏 Agradecimientos

- [Normalize.css](https://necolas.github.io/normalize.css/) - CSS reset
- [Font Awesome](https://fontawesome.com/) - Iconografía
- [Google Fonts](https://fonts.google.com/) - Tipografía Montserrat

---

⭐ Si este proyecto te ha sido útil, ¡no olvides darle una estrella!