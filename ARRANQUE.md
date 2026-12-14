# Guía de arranque del laboratorio

Procedimiento completo para desplegar el laboratorio desde cero en un equipo Linux con Docker. Cada paso termina con una comprobación; conviene no avanzar al siguiente hasta que la anterior sea correcta.

El tiempo total es de unos 25–30 minutos la primera vez (la mayor parte, en la construcción de imágenes) y de unos 3 minutos en los arranques posteriores.

---

## 1. Requisitos del sistema

- Linux x86_64 con 4 o más núcleos, 16 GB de RAM y 30 GB de disco libres
- Docker Engine con Docker Compose v2

```bash
# Docker Compose v2
docker compose version            # debe indicar v2.x

# Parámetro del kernel que necesita OpenSearch (persistente)
sudo sysctl -w vm.max_map_count=262144
grep -q "vm.max_map_count" /etc/sysctl.conf || \
    echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf

# Espacio libre en el directorio de trabajo
df -h .                           # al menos 30 GB libres
```

## 2. Obtener el proyecto

```bash
git clone https://github.com/AlejandroMM2/Ransomware-simulator
cd Ransomware-simulator
```

> **Si ya había una instalación anterior** y se quiere empezar de cero, hay que eliminar sus contenedores y volúmenes desde el directorio de esa instalación:
> ```bash
> docker compose down -v
> ```
> ⚠️ Esto borra los datos de Wazuh, MinIO y los repositorios de copia del laboratorio.

## 3. Variables de entorno

```bash
cp .env.example .env
```

Las contraseñas de `.env.example` son credenciales sintéticas de laboratorio y funcionan tal cual. Si se cambian, deben ser **solo alfanuméricas** (letras y números): los símbolos se corrompen al pasar por `sed`, los entrypoints y los ficheros YAML/JSON.

## 4. Certificados TLS

```bash
chmod +x generate_certs.sh scripts/*.sh
./generate_certs.sh
```

**Comprobación:** la salida final del script debe mostrar:

- el mismo *Issuer* en todos los certificados;
- el DN del administrador exactamente igual a `subject=CN = admin, OU = Wazuh, O = Wazuh, L = California, C = US`;
- el SAN del indexer con `DNS:wazuh-indexer`.

Si alguna de estas comprobaciones falla, el plugin de seguridad del indexer no podrá inicializarse en el paso 6.

## 4b. Generar las claves SSH del laboratorio (las privadas no se versionan)
```bash
bash scripts/generate_ssh_keys.sh
```

## 5. Construir las imágenes

```bash
docker compose build
```

Tarda 15–20 minutos la primera vez (descarga las imágenes base de Wazuh, Kali, Ubuntu y MinIO). Si alguna construcción falla, hay que resolverlo antes de continuar.

## 6. Arranque en dos etapas

### Etapa A: indexer e inicialización de seguridad

```bash
docker compose up -d wazuh-indexer

echo "Esperando a que el indexer esté healthy..."
until [ "$(docker inspect -f '{{.State.Health.Status}}' wazuh-indexer 2>/dev/null)" = "healthy" ]; do
    sleep 5; echo -n "."
done
echo " OK"
```

En este punto es normal que los logs del indexer muestren errores del tipo `no such index [.opendistro_security]`: el índice de seguridad se crea a continuación.

Inicializar el plugin de seguridad (**solo una vez por instalación**):

```bash
docker exec wazuh-indexer bash -c '
    export OPENSEARCH_JAVA_HOME=/usr/share/wazuh-indexer/jdk
    bash /usr/share/wazuh-indexer/plugins/opensearch-security/tools/securityadmin.sh \
        -cd /usr/share/wazuh-indexer/opensearch-security/ \
        -nhnv \
        -cacert /usr/share/wazuh-indexer/certs/root-ca.pem \
        -cert /usr/share/wazuh-indexer/certs/admin.pem \
        -key /usr/share/wazuh-indexer/certs/admin-key.pem \
        -h localhost -p 9200 -icl
'
```

**Comprobación:** debe terminar con `Done with success`. Si devuelve un error de conexión, esperar unos 30 s y repetir.

### Etapa B: resto del laboratorio

```bash
docker compose up -d
```

Docker Compose respeta el orden de dependencias: el manager arranca cuando el indexer está *healthy*, y las víctimas, el atacante, el dashboard y `restic-sftp` cuando lo está el manager. MinIO y `minio-init` arrancan en paralelo.

## 7. Configuración posterior al arranque

```bash
bash scripts/post_start.sh
```

Este script es idempotente (se puede ejecutar varias veces sin efectos adicionales) y:

1. comprueba que el índice de seguridad existe y lo inicializa si falta;
2. crea los grupos de agentes `lab-victims`, `lab-attacker` y `lab-backup`;
3. configura el manager para leer los eventos de los escenarios (`runner.jsonl`);
4. activa la integración con Telegram si `TELEGRAM_BOT_TOKEN` y `TELEGRAM_CHAT_ID` están definidos en `.env` (opcional).

Después, reiniciar los agentes para que se registren en sus grupos:

```bash
docker compose restart fileserver workstation attacker restic-sftp
sleep 30
docker exec wazuh-manager /var/ossec/bin/agent_control -l
```

**Comprobación:** los cuatro agentes deben aparecer como `Active`.

## 8. Verificación completa

```bash
./scripts/verify_lab.sh
```

Todas las comprobaciones deben pasar antes de lanzar ningún escenario.

## 9. Acceso al dashboard

- URL: `https://localhost` (solo accesible desde el propio equipo; el certificado es de la CA del laboratorio, por lo que el navegador mostrará un aviso)
- Usuario: `admin`
- Contraseña: el valor de `INDEXER_PASSWORD` en `.env`

---

## Resolución de problemas

### El indexer no llega a *healthy*

```bash
docker compose logs --tail 100 wazuh-indexer
```

Las causas habituales son `bootstrap check failure` o `max_map_count` (revisar el paso 1) y errores de certificados (revisar el paso 4).

### `securityadmin.sh` falla con «is not an admin user»

El DN del certificado de administrador no coincide con el que espera la imagen. Hay que regenerar los certificados y empezar desde un indexer vacío:

```bash
./generate_certs.sh
docker compose down -v          # ⚠️ borra los volúmenes del laboratorio
docker compose up -d wazuh-indexer
# repetir la etapa A del paso 6
```

### Filebeat no conecta con el indexer (*Unauthorized*)

La contraseña que envía Filebeat no coincide con la del usuario `admin` del indexer:

```bash
# Contraseña configurada en Filebeat
docker exec wazuh-manager grep "^  password" /etc/filebeat/filebeat.yml

# Prueba directa contra el indexer con la contraseña de .env
docker exec wazuh-manager curl -sk -u "admin:<INDEXER_PASSWORD>" \
    https://wazuh-indexer:9200/_cluster/health
```

Si no coinciden, hay que ajustar la de Filebeat al valor de `INDEXER_PASSWORD` y reiniciar el servicio:

```bash
docker exec wazuh-manager sed -i "s|^  password:.*|  password: '<INDEXER_PASSWORD>'|" /etc/filebeat/filebeat.yml
docker exec wazuh-manager service filebeat restart
```

### Un agente aparece como *Disconnected*

```bash
docker exec fileserver tail -30 /var/ossec/logs/ossec.log
```

Normalmente el manager todavía no estaba disponible cuando arrancó el agente. Esperar un minuto o reiniciar ese contenedor.

---

## Copia de la configuración validada

Cuando `verify_lab.sh` pase todas las comprobaciones, conviene guardar la configuración que ha funcionado:

```bash
mkdir -p backups
tar czf backups/setup_ok_$(date +%Y%m%d_%H%M%S).tar.gz \
    docker-compose.yml .env certs/ lab-config/ scripts/ generate_certs.sh
```

`backups/`, `.env` y `certs/` contienen material local y **no deben subirse al repositorio**.
