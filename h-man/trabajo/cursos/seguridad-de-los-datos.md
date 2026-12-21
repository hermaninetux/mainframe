## Introduccion

### Principios de la seguridad e la informacion

* Confidencialidad: Acceso limitado y controlado a los datos, solo accecible por personas autorizadas
* Integridad: La informacion se mantiene  y no se altera
* Disponibilidad: Garantizar acceso a los datos
* autenticidad: La informacion viene de una fuente fiable
* Trazabilidad: Se puede ver el historial de acciones, cambios o accesos realizados sobre los datos

#### Buenas practicas

* Definir una politica de seguridad de la información alineada con los objetivos del negocio: PSSI
* Clasificar la información según su nivel de criticidad (personal, pública, interna, restringida, externa):ER9010
* Implementar controles fisicos (acceso a instalaciones, ER9027) y lógicos (contraseñas, cifrado), ER9003
* Realizar evaluaciones de riesgos periódicas, PO9009

#### Recomendaciones adicionales

* Implementar un Sistema de Gestión de Seguridad de la Información (SGSI)
* Uso de herramientas de monitorización y detección temprana
* Auditorias internas y externas para verificar cumplimiento
* Integrar la seguridad en la cultura organizacional 

#### Consecuencias del incumplimiento

* Robo de datos sensibles (impacto económico y reputacional)
* Manipulación de información crítica, afectando decisiones estratégicas
* Interrupción de servicios esenciales, causando pérdida de productividad
* Sanciones legales por incumplimiento normativo (RGPD, NIS2)

### Gestión de contraseñas y control de accesos

Pilares fundamentales para garantizar que solo las personas autorizadas accedan a los sistemas y datos corporativos

#### Buenas prácticas

* Establecer políticas de contraseñas seguras (longitud mínima, complejidad, caducidad)
* Implementar MFA en todos los accesos
* No compartir credenciales
* Usar gestores de contraseñas corporativos para evitar almacenamiento inseguro
* Revisar y revocar accesos de empleados que ya no pertenecen a la organización
* Segmentar accesos según roles (RBAC)

#### Recomendaciones adicionales

* Implementar soluciones IAM (Identity and Access Management)
* Monitorizar accesos privilegiados con herramientas PAM (Privileged Access Management)
* Realizar auditorías periódicas de cuentas de usuario y permisos
* Integrar alertas para accesos sospechosos
* Principio de mínimo privilegio

#### Consecuencias del incumplimiento

* Acceso indebido a sistemas por credenciales débiles o filtradas
* Robo de información confidencial
* Compromiso de cuentas privilegiadas, lo que puede derivar en ataques internos o externos
* Sanciones legales por incumplimiento de normativas

### Dispositivos externos y USB

El uso de dispositivos externos (memorias USB, discos duros, smartphones) representa un riesgo importante para la seguridad de la información, ya que pueden ser vectores de malware, provocar fugas de datos o facilitar accesos no autorizados

#### Buenas prácticas

* Evitar conectar dispositivos externos no autorizados al equipo corporativo
* Usar únicamente dispositivos corporativos cifrados y aprobados por la organización
* Analizar con antivirus cualquier dispositivo antes de abrir archivos
* No copiar información sensible a dispositivos externos sin autorización
* Desactivar la ejecución automática de dispositivos externos
* Mantener control físico sobre los dispositivos para evitar pérdida o robo
* Reportar inmediatamente cualquier dispositivo perdido o sospechoso

#### Recomendaciones adicionales

* Aplicar las normas sobre uso de dispositivos externos (ER9025)
* Formación periódica sobre riesgos asociados a dispositivos externos
* Considerar alternativas seguras como almacenamiento en la nube corporativa

#### Consecuencias del incumplimiento

* Infección por malware que puede comprometer toda la red corporativa
* Fuga de información confidencial con impacto legal y económico
* Accesos no autorizados a datos críticos
* Incumplimiento normativo con sanciones (GDPR, NIS2, DORA, ENS, ...)
* Daño reputacional y pérdida de confianza de clientes

### Herramientas de colaboración

El uso de herramientas de colaboración (como Google Drive, Dropbox, Github) debe realizarse bajo políticas estrictas para evitar la exposición de información confidencial. Está prohibido subir documentos sensibles a plataformas públicas o sin control


#### Buenas prácticas

* No subir documentación de clientes e Inetum a herramientas de colaboración públicas
* Usar plataformas corporativas seguras con cifrado y autenticación
* Configurar permisos restringidos (solo acceso a usuarios autorizados)
* Auditar accesos y compartir enlaces con caducidad
* No usar cuentas personales para documentos corporativos

#### Recomendaciones adicionales

* Clasificar y etiquetar documentos según su nivel de sensibilidad
* Limitar la descarga y copia en dispositivos no gestionados
* Revisar periódicamente permisos y accesos obsoletos
* Formación sobre riesgos y buenas prácticas en colaboración segura

#### Consecuencias del incumplimiento

* Fuga de datos sensibles por enlaces públicos
* Incumplimiento normativo (GDPR, NIS2, DORA, ENS, ...)
* Pérdida de propiedad intelectual
* Daño reputacional y pérdida de confianza

### Política de uso de dispositivos

En Inetum no está permitido el uso ordenadores personales (propiedad del empleado) para realizar tareas corporativas. Solo se deben utilizar portátiles corporativos, que cuentan con configuraciones seguras, cifrado y monitorización continua para proteger la información. El uso de dispositivos personales (BYOD) sin control incrementa riesgos de seguridad y cumplimiento


#### Buenas prácticas

* Provisión segura de dispositivos corporativos
* Configuración estándar con cifrado y antivirus
* Bloqueo de dispositivos no autorizados en la red corporativa
* Cumplir con políticas internas de seguridad

#### Recomendaciones adicionales

* No sincronizar archivos de trabajo en equipos personales
* Formación periódica sobre riesgos de uso de BYOD
* Separación entre vida personal y laboral

#### Consecuencias del incumplimiento

* Riesgo de malware por el uso de dispositivos personales
* Fuga de datos
* Falta de cifrado y pérdida de datos
* Incumplimiento normativo (GDPR, NIS2, DORA, ENS, ...) con posibles sanciones económicas
* Exposición de credenciales