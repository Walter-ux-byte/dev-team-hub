New-Item -ItemType Directory -Path equipo -Force | Out-Null
@'
# Perfil de Miembro del Equipo
## Nombre Completo: Leonardo Javier Atiencia Casa
## Rol: Desarrollador / Especialista en Testing
## Habilidades Principales: Git, Python, HTML/CSS
## Contribución al Proyecto: Módulo de perfil y herramientas
> 'El código limpio es el mejor regalo para tu equipo.'
'@ | Out-File -FilePath equipo\estudiante-b.md -Encoding utf8
Get-Content equipo\estudiante-b.md
## GitHub: @LIONARSH
