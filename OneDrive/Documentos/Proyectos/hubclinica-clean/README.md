# 🧹 HubClinica-Clean - Versión Limpia del Sistema

## 📋 Descripción
Versión simplificada y limpia del sistema de gestión hospitalaria HubClinica. Esta versión sirve como base/backup sin las funcionalidades avanzadas, ideal para desarrollo inicial o como plantilla.

## 🚀 URL de Despliegue
- **Demo**: [hubclinica-clean.vercel.app](https://hubclinica-clean.vercel.app)
- **Repositorio**: https://github.com/jutopa31/hubclinica-clean

## 🎯 Propósito
Esta es la **versión LIMPIA** que sirve como:
- ✅ **Backup** del proyecto original
- ✅ **Plantilla base** para nuevos desarrollos
- ✅ **Versión simplificada** sin complejidades
- ✅ **Referencia** de funcionalidad básica

## ⚡ Funcionalidades Básicas

### 📊 Dashboard Básico
- Métricas simples del personal médico
- Visualización básica de guardias
- Información esencial de sectores

### 🏢 Sectores Simplificados
- Vista básica de distribución médica
- Información estática de pisos
- Sin funcionalidades de edición

### 📅 Guardias Básicas
- Calendario simple de turnos
- Rotación básica por grupos
- Visualización de estados

### 👥 Lista de Médicos
- Base de datos básica
- Estados simples: Disponible, Guardia, Franco
- Sin gestión avanzada

## ❌ Funcionalidades NO Incluidas
Esta versión **NO incluye**:
- ❌ Sistema de eventualidades/licencias
- ❌ Gestión avanzada de vacaciones
- ❌ Reasignaciones temporales
- ❌ Modales de gestión
- ❌ Búsqueda avanzada de médicos
- ❌ Alertas inteligentes
- ❌ Ausencias médicas
- ❌ Sistema de aprobaciones

## 🛠️ Tecnologías
- **Frontend**: React + TypeScript + Vite
- **UI**: TailwindCSS + Lucide Icons (básico)
- **Estado**: React Hooks básico
- **Despliegue**: Vercel

## 📁 Estructura Simplificada
```
src/
├── components/
│   └── HubMedicina.tsx     # Componente básico (~400 líneas)
├── App.tsx
└── main.tsx
```

## 🔧 Instalación y Desarrollo
```bash
# Clonar repositorio
git clone https://github.com/jutopa31/hubclinica-clean.git

# Instalar dependencias
npm install

# Ejecutar en desarrollo
npm run dev

# Compilar para producción
npm run build
```

## 📈 Métricas del Proyecto
- **Líneas de código**: ~400 líneas principales
- **Componentes**: 3 componentes básicos
- **Funcionalidades**: 4 módulos básicos
- **Tipos TypeScript**: 3 interfaces básicas

## 🔄 Relación con HubClinica Completo
```
hubclinica-clean (ESTA VERSIÓN)    →    HubClinica (VERSIÓN COMPLETA)
├── Dashboard básico               →    Dashboard avanzado + alertas
├── Sectores simples               →    Sectores editables + asignación
├── Guardias básicas               →    Guardias + eventualidades
├── Lista médicos                  →    Gestión completa + vacaciones
└── Sin modales                    →    Modales avanzados + búsqueda
```

## 🚀 Para Funcionalidades Completas
Si necesitas las funcionalidades avanzadas como:
- Gestión de licencias y vacaciones
- Sistema de eventualidades
- Reasignaciones temporales
- Alertas inteligentes
- Modales de gestión

👉 **Usa el proyecto completo**: [HubClinica](https://github.com/jutopa31/HubClinica)

## 👨‍💻 Desarrollo
- **Desarrollador Principal**: jutopa31
- **Última actualización**: Septiembre 2025
- **Estado**: Backup/Plantilla activo

---
**⚠️ IMPORTANTE**: Esta es la versión LIMPIA. Para el sistema completo con todas las funcionalidades, usar [HubClinica](https://github.com/jutopa31/HubClinica).