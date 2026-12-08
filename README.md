# Ransomware-simulator

**Evaluación de estrategias de backup ante ransomware**: un laboratorio reproducible en contenedores con el SIEM Wazuh y copias inmutables (S3 Object Lock).

Trabajo Fin de Grado · Grado en Ingeniería Informática · UNED
Autor: Alejandro Martínez Martínez · Tutor: Antonio Robles Gómez · Diciembre de 2026
Memoria completa: [`tfg_latex/main.pdf`](tfg_latex/main.pdf)

---

## Qué es

Un laboratorio de 9 contenedores Docker que simula una infraestructura empresarial mínima (servidor de ficheros, workstation, atacante, dos destinos de copia y el SIEM Wazuh). Con él se comparan, de forma automatizada, tres estrategias de copia de seguridad frente a cuatro técnicas de MITRE ATT&CK:

| Estrategia | Descripción |
|---|---|
| **A** | Sin copia (control) |
| **B** | Restic sobre SFTP (copia convencional; la credencial de backup puede borrar) |
| **C** | Restic sobre MinIO con Object Lock COMPLIANCE (30 días) y una credencial sin permiso de borrado (IAM Deny) |

| Escenario | Técnica |
|---|---|
| E1 · Cifrado masivo | T1486 |
| E2 · Destrucción de copias | T1490 |
| E3 · Movimiento lateral por SSH | T1021.004 |
| E4 · Exfiltración | T1041 |

Diseño factorial **4 × 3 × 20 = 240 ejecuciones**, en orden aleatorio con semilla fija (42).

## Resultados principales

- **Disponibilidad (H3):** ante la destrucción de copias (E2), B recupera **0/20** y C **20/20** (test exacto de Fisher, p < 0,001). En E2, el borrado lo rechaza la política IAM de mínimo privilegio; Object Lock protege además las versiones ya escritas.
- **Velocidad (H1):** el tiempo de restauración puro es de 1,34 s en C frente a 2,22 s en B (−39 %, δ de Cliff = 1,0). La ventaja se debe al protocolo (S3 frente a SFTP), no a Object Lock. El MTTR extremo a extremo no separa las estrategias.
- **Detección (H2):** las medianas de T_detect van de 0,4 a 11,2 s en las 12 celdas, muy por debajo del umbral de 60 s.

El detalle completo está en [`results/estadisticas.txt`](results/estadisticas.txt) y en el capítulo 5 de la memoria.

## ⚠️ Uso responsable

Este repositorio contiene un **simulador de ransomware con fines académicos y defensivos**:

- `simulators/encryptor.py` solo actúa sobre rutas de una lista blanca (`/opt/labprueba`, `/home/lab/labprueba`, `/tmp/labprueba`) y aborta con cualquier otra.
- Usa una **clave fija de laboratorio** y marca los ficheros, de modo que siempre se pueden descifrar (`--action decrypt`).
- No tiene propagación, persistencia ni técnicas de evasión.
- Las credenciales del repositorio (`.env.example` y scripts) son **sintéticas y solo para el laboratorio**.

Ejecútalo únicamente dentro del laboratorio aislado.

## Requisitos

- Linux x86_64 con 4 o más núcleos, **16 GB de RAM** (el stack consume unos 6 GB en reposo) y **30 GB** libres
- Docker Engine con Docker Compose v2
- `vm.max_map_count ≥ 262144` (requisito de OpenSearch)
- Python 3 con `scipy`, `numpy`, `pandas` y `matplotlib` (solo para el análisis)

## Puesta en marcha

```bash
git clone https://github.com/AlejandroMM2/Ransomware-simulator
cd Ransomware-simulator

sudo sysctl -w vm.max_map_count=262144
cp .env.example .env
./generate_certs.sh
docker compose build                 # 15-20 min la primera vez

# Etapa A: indexer + inicialización del plugin de seguridad (una sola vez)
docker compose up -d wazuh-indexer
# (esperar a que esté healthy y ejecutar securityadmin.sh: ver el anexo C de la memoria)

# Etapa B: resto del stack
docker compose up -d
bash scripts/post_start.sh
bash scripts/verify_lab.sh           # todos los checks deben pasar
```

El arranque completo tarda unos 3 minutos. La guía detallada, incluido el comando de `securityadmin.sh`, está en el **anexo C de la memoria**.

## Reproducir el experimento y el análisis

```bash
# Campaña completa (~5,5 h). Genera results/raw_<fecha_hora>.csv
python3 experiment_runner.py
python3 experiment_runner.py --dry-run                     # solo muestra el plan
python3 experiment_runner.py --scenario E2 --strategy C --reps 1

# Análisis estadístico, figuras y tabla LaTeX a partir de los datos publicados
bash 00_ejecutar_todo.sh --csv datos/raw_experimento.csv
```

## Estructura

```
├── docker-compose.yml          # definición de los 9 contenedores
├── experiment_runner.py        # orquestador de las 240 ejecuciones
├── 00_ejecutar_todo.sh         # análisis: 01_estadística → 02_figuras → 03_tabla LaTeX
├── datos/raw_experimento.csv   # datos del experimento (240 filas)
├── results/                    # estadísticas y tabla de resultados
├── dockerfiles/                # imágenes de fileserver, workstation, attacker y restic-sftp
├── lab-config/
│   ├── minio/                  # políticas IAM (restic-c sin permiso de borrado)
│   ├── wazuh/                  # 11 reglas propias, configuración de agentes, integración Telegram
│   └── ssh-keys/               # solo claves públicas
├── scripts/
│   ├── reset_lab.sh            # reset y creación verificada de la copia
│   ├── playbooks/              # recuperación A / B / C con verificación SHA-256
│   └── ...                     # entrypoints, post_start, verify_lab
├── simulators/
│   ├── encryptor.py            # cifrador sintético (lista blanca de rutas)
│   └── scenarios/              # e1_local, e2_destroy, e3_lateral, e4_exfil
└── tfg_latex/                  # fuentes y PDF de la memoria
```

## Licencia

MIT. Consulta [LICENSE](LICENSE).
