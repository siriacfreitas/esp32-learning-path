# ESP32 Learning Path

Estudos práticos de firmware para ESP32 com **ESP-IDF** e **FreeRTOS**, em C. Cada pasta é um projeto independente, com código comentado e um README que explica o problema e o resultado.

## Conteúdo

### RTOS

| Projeto | Assunto |
| --- | --- |
| [rtos01_queue](01-training-gph-zeigo/01-gph-training-rtos/rtos01_queue) | Produtor e consumidor com filas, incluindo o caso de fila cheia |
| [rtos02_race](01-training-gph-zeigo/01-gph-training-rtos/rtos02_race) | Condição de corrida em variável compartilhada |
| [rtos03_mutex](01-training-gph-zeigo/01-gph-training-rtos/rtos03_mutex) | Correção da condição de corrida com mutex |
| [rtos04_semph](01-training-gph-zeigo/01-gph-training-rtos/rtos04_semph) | Sincronização de tarefas com semáforo binário |
| [rtos05_dlock](01-training-gph-zeigo/01-gph-training-rtos/rtos05_dlock) | Como um deadlock acontece e como evitá-lo |
| [rtos06_evgrp](01-training-gph-zeigo/01-gph-training-rtos/rtos06_evgrp) | Espera por vários sensores com event groups |

### Componentes reutilizáveis

| Projeto | Assunto |
| --- | --- |
| [comp_led_rgb](01-training-gph-zeigo/02-firmware-modularity/comp_led_rgb) | Componente para LED RGB com PWM (LEDC) |

### Armazenamento

| Projeto | Assunto |
| --- | --- |
| [stg01_nvs](01-training-gph-zeigo/03-storage-systems/stg01_nvs) | Contador de falhas persistente em NVS, com bloqueio após reinícios seguidos |
| [stg02_spiffs](01-training-gph-zeigo/03-storage-systems/stg02_spiffs) | Datalogger com NVS e SPIFFS |
| [stg03_sd](01-training-gph-zeigo/03-storage-systems/stg03_sd) | Cartão SD com SPIFFS de reserva e sincronização quando o cartão volta |
| [stg04_littlefs](01-training-gph-zeigo/03-storage-systems/stg04_littlefs) | Componente LittleFS protegido por mutex |

## Como compilar

Com o [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/) 5.x instalado, entre na pasta de um projeto e rode:

```bash
idf.py set-target esp32
idf.py build flash monitor
```

## Contexto

Os projetos fazem parte do treinamento interno do Grupo de Pesquisa em Hardware (GPH/UFRN), orientado pelo Prof. José Igo Soares Camilo. Atividades da disciplina EGM0029, Sistemas Embarcados para Controle e Automação, estão em [esp32-projects](https://github.com/siriacfreitas/esp32-projects).
