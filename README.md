# Servicios de red · de la dirección IP al servicio

![ASIR · DHCP · BIND9 · Corosync](docs/images/tecnologias.svg)

Dieciséis memorias permiten seguir el recorrido de un cliente desde que obtiene una configuración IP hasta que accede a un servicio por nombre. Los ejercicios de clúster amplían el análisis a la continuidad cuando falla un nodo.

## Guía de los documentos

| Documento | Qué conviene observar |
|:---|:---|
| [Configuración inicial](DHCP-RafaelOsunaVentura) | Tres entregas permiten contrastar lo que ofrece el servidor con lo que recibe el equipo. La dirección asignada, la puerta de enlace y el DNS cumplen funciones distintas. |
| [Resolución de nombres](DNS-RafaelOsunaVentura/DNSBIND9-RafaelOsunaVentura.pdf) | El laboratorio de BIND9 permite comparar una respuesta del servidor con una entrada en el fichero local de nombres. Esta distinción importa al interpretar una prueba de acceso. |
| [Aplicación](servidorWeb-RafaelOsunaVEntura/HTTP-RafaelOsunaVentura.pdf) | Los ejercicios de HTTP y FTP documentan servicios sobre la red configurada. Correo, SSH y VNC tienen memorias propias. |
| [Disponibilidad](ClusterDebian-RafaelOsunaVEntura.pdf) | La práctica de Debian incluye SSH y Corosync. El ejercicio de Windows Server 2008 ofrece otro contexto para estudiar nodos y recursos compartidos. |
| [Observación](Wireshark-RafaelOsunaVentura.pdf) | La captura de tráfico permite ordenar las peticiones y separar la fase de resolución de la comunicación con el servicio. |

**Material complementario** · [Cluster2008-RafaelOsunaVentura.pdf](Cluster2008-RafaelOsunaVentura.pdf)

## Recorrido de lectura

```mermaid
flowchart LR
    A["Configuración DHCP"] --> B["Consulta DNS"]
    B --> C["Acceso HTTP"]
    C --> D["Observación del tráfico"]
```

## Cómo explorar la entrega

Consulta los PDF en el orden del diagrama. Para repetir las prácticas, usa máquinas virtuales conectadas a una red interna de laboratorio. Mantén DHCP separado de la red doméstica y trata los servicios y versiones históricos como material de estudio.

### Caso de análisis

Si una página responde por IP y falla por nombre, empieza por comparar la resolución del cliente y el registro que devuelve el servidor. Si ambos coinciden, revisa el nombre de host que espera el servicio web.

## Cómo aislar un fallo de servicio

Las 91 páginas corresponden a prácticas independientes. Esta matriz recoge los entornos históricos y propone una comprobación para cada uno si se reconstruye el laboratorio.

| Memoria | Entorno documentado | Evidencia que interesa recoger |
|:---|:---|:---|
| DHCP2 | Ubuntu y Windows Server 2008 | Concesión, dirección, puerta de enlace y DNS recibidos por el cliente |
| DNSBIND9 | BIND 9 en Ubuntu 16.04 | Respuesta del servidor de la zona y resultado desde el cliente |
| HTTP | Apache 2 e IIS | Nombre solicitado, estado HTTP y contenido devuelto por el sitio seleccionado |
| ClusterDebian | Corosync, Pacemaker y Apache | Nodo propietario del recurso y primera respuesta correcta tras el cambio |

Si el navegador falla, comprobar primero la concesión del cliente y la resolución del nombre. Una respuesta HTTP válida con el contenido de otro sitio orienta la revisión hacia la selección del alojamiento virtual. En un clúster interesa registrar también el intervalo sin servicio que percibió el cliente.

## Verificación y límites

Se abrieron 16 PDF. La colección contiene memorias de prácticas, sin máquinas virtuales ni un despliegue automatizado para ejecutar.

**Próximo paso.** Reconstruir las topologías en un entorno aislado y medir los tiempos de recuperación de los dos escenarios de clúster.

---

Rafael Osuna Ventura · [Licencia](LICENSE)
