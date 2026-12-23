<p align="center">
  <img src="banner.png" alt="Vínculo Vial: avisos anónimos entre conductores" width="100%">
</p>

**Vínculo Vial** es una app Android para que un conductor le avise a otro, solo con la patente y sin que ninguno conozca la identidad del otro, que pasa algo con su auto: por ejemplo, que tiene un golpe o que está tapando una entrada. El aviso lleva dos fotos que valida un modelo de IA antes de llegar al dueño, y se conversa a través de ViVIAna, el asistente del sistema.

> **In English:** Vínculo Vial is an Android app that lets drivers notify each other anonymously using only the license plate. Photo evidence is validated by an AI cascade (RF-DETR, DINOv2 and PARSeq on ONNX Runtime), and third-party plates are redacted before the owner sees it. The backend is an event-driven microservice architecture (Go, Python, Kong, RabbitMQ, PostgreSQL) deployable to AWS with Terraform. Final-year thesis project, UADE (Argentina), 2026.

## Cómo funciona

1. El emisor escanea la patente con la cámara. La patente se cifra en el teléfono y ningún servicio intermedio la ve en claro.
2. Saca dos fotos: el auto y la patente.
3. La IA comprueba que en las fotos haya un vehículo, que sea el mismo en las dos y que la patente coincida, y tapa las patentes de terceros.
4. Si la evidencia es válida, el dueño recibe una notificación push y ve el aviso en su buzón, como un chat con ViVIAna.
5. El sistema nunca le dice al emisor si la patente tiene dueño registrado: si se registra más tarde, recibe los avisos pendientes.

## Arquitectura

```mermaid
flowchart LR
    app["App Android"] -- "HTTPS · Play Integrity" --> kong["Kong<br/>API Gateway"]
    kong --> identity["Identity"]
    kong --> vehicle["Vehicle"]
    kong --> alert["Alert"]
    kong --> benefits["Benefits"]
    kong --> notification["Notification"]
    alert --> vehicle
    alert --> identity
    alert -- "eventos" --> mq[("RabbitMQ")]
    mq --> ia["IA<br/>cascada ONNX"]
    ia -- "veredicto" --> mq
    mq --> notification
    mq --> audit["Audit"]
    mq --> identity
    alert --> s3[("S3<br/>evidencia")]
    ia --> s3
    audit --> s3a[("S3<br/>Object Lock")]
    notification --> fcm(["Firebase Cloud<br/>Messaging"])
    core["Core<br/>job de arranque"] -. "colas y buckets" .-> mq
```

## Repositorios

| Repositorio | Qué hace | Stack |
|---|---|---|
| [vinculo-vial-frontend](https://github.com/vinculo-vial/vinculo-vial-frontend) | App Android: registro con DNI y prueba de vida, escaneo de patente, captura guiada de evidencia y buzón | Kotlin, Jetpack Compose, Hilt, CameraX, ML Kit |
| [vinculo-vial-gateway](https://github.com/vinculo-vial/vinculo-vial-gateway) | Único punto de entrada: enrutamiento, validación de la sesión y atestación de la app; nunca ve el contenido cifrado | Kong 3.7 (DB-less), plugins en Lua |
| [vinculo-vial-identity](https://github.com/vinculo-vial/vinculo-vial-identity) | Registro, inicio de sesión, verificación de email, recuperación de contraseña y baja de cuenta | Go, Gin, PostgreSQL |
| [vinculo-vial-vehicle](https://github.com/vinculo-vial/vinculo-vial-vehicle) | Vinculación de patentes a usuarios con cifrado y blind index | Go, PostgreSQL |
| [vinculo-vial-alert](https://github.com/vinculo-vial/vinculo-vial-alert) | Ciclo de vida de los avisos: intento, envío, entrega, feedback y reportes | Go, PostgreSQL, S3, RabbitMQ |
| [vinculo-vial-ia](https://github.com/vinculo-vial/vinculo-vial-ia) | Perito de evidencia: cascada de modelos, veredicto y redacción de patentes | Python, ONNX Runtime, OpenCV |
| [vinculo-vial-notification](https://github.com/vinculo-vial/vinculo-vial-notification) | Notificaciones push y emails | Go, Firebase Cloud Messaging, SMTP |
| [vinculo-vial-audit](https://github.com/vinculo-vial/vinculo-vial-audit) | Registro inmutable de los avisos entregados, para requerimientos judiciales | Go, PostgreSQL, S3 Object Lock |
| [vinculo-vial-benefits](https://github.com/vinculo-vial/vinculo-vial-benefits) | Códigos de descuento de partners, uno por persona y por campaña | Go, PostgreSQL |
| [vinculo-vial-core](https://github.com/vinculo-vial/vinculo-vial-core) | Job que declara la topología de RabbitMQ y los buckets de S3 | Go |
| [vinculo-vial-infra](https://github.com/vinculo-vial/vinculo-vial-infra) | Despliegue en AWS | Terraform |

## Decisiones destacadas

- **Privacidad por diseño.** La patente y las fotos viajan cifradas con HPKE desde el teléfono. Alert resuelve los dueños sin descifrar la patente y guarda las fotos sin poder leerlas; Vehicle busca por *blind index*.
- **IA con camino comercial.** Detector RF-DETR ajustado con Open Images, segmentador RF-DETR-Seg, re-identificación con DINOv2 ajustado con 3DRealCar y OCR con PARSeq. Todos corren en CPU con ONNX Runtime y tienen paper publicado y licencia que permite uso comercial.
- **Identidad verificada, avisos anónimos.** El registro valida DNI y prueba de vida en el dispositivo, con atestación de Play Integrity, pero ningún usuario ve la identidad de otro.
- **Arquitectura orientada a eventos.** RabbitMQ con outbox transaccional, reintentos y dead-letter; *fail-fast* y *circuit breaker* en las llamadas sincrónicas.
- **Retención acorde a la Ley 25.326.** Los originales se borran después de la redacción, y Audit conserva solo lo necesario, en un bucket con Object Lock.
- **Calidad en cada PR.** Al menos 85 % de cobertura en el código nuevo, escaneos con Trivy, govulncheck y Semgrep, y acciones de GitHub fijadas por SHA.
- **Infraestructura como código.** Terraform sobre servicios administrados de AWS: ECS Fargate, ALB, RDS PostgreSQL, Amazon MQ, SES, S3 y Cloud Map.

## Casos de uso

1. Registro con validación de email y biométrica
2. Inicio de sesión con inicio rápido
3. Recuperación de contraseña
4. Vinculación de vehículo
5. Escaneo de patente, captura de evidencia, validación y envío
6. Recepción de la notificación y lectura en el buzón
7. Obtención de un código de beneficio
8. Baja de cuenta

## Equipo

[@matiasfelau](https://github.com/matiasfelau) y [@Arifb00](https://github.com/Arifb00), Licenciatura en Gestión de Tecnologías de la Información, UADE.

Proyecto finalizado en diciembre de 2026; los repositorios quedan archivados como referencia. El código no tiene una licencia abierta: se puede leer y estudiar, pero no reutilizar sin permiso. Los releases que distribuyen pesos de IA o APKs incluyen las licencias y los avisos de terceros.
