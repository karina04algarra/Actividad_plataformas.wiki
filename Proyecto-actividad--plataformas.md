Proyecto actividad plataformas
Enlace al modelo conceptual que contiene clases, atributos y asociaciones y glosario de términos.
https://app.genmymodel.com/api/projects/_5geAcP8ZEe2JlLbgf0QSMg/diagrams/_5gengv8ZEe2JlLbgf0QSMg/svg

# Clase Plataforma con atributos, tipo y relación: 

    nombre: string;
    logo: string;
    descripcion: string;
    empresa_patrocinadora: string;
   

# Clase Streamer con atributos, tipo y relación: 

    nickname: string;
    descripcion: string;
    redes_sociales: string;
    Relación: de composición - (uno 1 a uno o muchos 1..*) con: canal: Canal[];


# Clase Categoria con atributos, tipo y relación: 

    nombre: string;
    descripcion: string;
    imagen: string;
    Relación: de composición - (uno o muchos 1..* a muchos *) con: stream: Estream[];


# Clase Stream con atributos, tipo y relación: 

    categoria: string;
    Relación: de composición - (muchos * a uno o muchos 1..* ) con: plataforma: plataforma[] 
  


# Clase Canal con atributos y tipo:
    nombre: string;
    banner: string;
    descripcion: string;
    Relación: de composición - (muchos * a uno 1 ) con: Plataforma 
    
