---
title: Instale el conector de Commerce Optimizer y verifique la sincronización
description: Utilice Adobe CX Enterprise Coworker para instalar el conector de Commerce Optimizer en Commerce PaaS, habilitar la integración y comprobar la sincronización inicial del catálogo.
feature:
  - Paas
  - Install
  - Integration
  - Catalog Management
topic: Commerce
role: Admin, User
level: Intermediate
doc-type: Technical Video
duration: 328
last-substantial-update: 2026-12-14
jira: KT-23401
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: ef0c45ae-6bee-4821-a65e-e1e118e8a01c
    internal-label: Commerce Optimizer
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
TQID: https://experienceleague.adobe.com/nryhlpvV5S1RIrVY2wpG7i0vNmt0EMwCsN0IFEX6sC4
source-git-commit: 784cb93358e13c078cb3b29ebcf723c2cc0e10d6
workflow-type: tm+mt
source-wordcount: '229'
ht-degree: 0%
---
# Instale el conector de Commerce Optimizer y verifique la sincronización

Descubra cómo Adobe CX Enterprise Coworker le guía a través de la instalación del conector de Adobe Commerce Optimizer en Adobe Commerce en la infraestructura en la nube (PaaS), la activación de la integración y la verificación de la sincronización inicial del catálogo. Esta sesión continúa la serie después de recopilar los detalles de conexión y las credenciales de la API.

## ¿Para quién es este vídeo?

* Administradores de Adobe Commerce
* Usuarios que configuran una integración de Commerce Optimizer asistida por compañeros con un back-end de Commerce

## Contenido de vídeo

* Utilice el comando Compositor de compañeros y el copiloto en el código VS para instalar el conector, validar los cambios locales e implementarlos en el entorno de Commerce Cloud.
* Habilite la integración con `bin/magento aco:config:init` mediante el identificador de organización, el identificador de inquilino, el identificador de cliente y el secreto de cliente recopilados para la conexión. El ID de inquilino es el ID de instancia de Commerce Optimizer.
* Compruebe la sincronización inicial en **Sistema > Transferencia de datos > Estado de sincronización de fuente de datos** en el administrador de Commerce y **Sincronización de datos** en Commerce Optimizer.

Mantenga las credenciales de la API privadas, especialmente el secreto del cliente. Este tutorial del conector se aplica a los back-end de Adobe Commerce Cloud o Commerce autoalojados; omítalo si utiliza un back-end comercial diferente.

Con el conector instalado y la sincronización del catálogo verificada, vuelva a Coworker para el siguiente paso de la implementación.

>[!VIDEO](https://video.tv.adobe.com/v/3510542?captions=spa&learn=on)
