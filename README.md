# git-tutorial
Tutorial de Git y Github  

Para configurar usuario y email  
   git config --global user.name "Nombre y Apellidos"  
   git config --global user.email "tu-correo@correo-que-sea.com"  
  
Para verificar la configuración anterior:  
   git config --list  
  
Para configurar el repositorio remoto donde vamos a publicar:  
   git remote add origin https://github.com/usuario/repositorio.git  
  
Añadir un nuevo remoto:  
   git remote add origin <url-del-repositorio>  
   
Verificar remotos configurados:  
git remote -v
