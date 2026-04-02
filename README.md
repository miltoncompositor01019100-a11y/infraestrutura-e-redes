#!/bin/bash

# --- Configurações ---
# Lista de IPs ou Hostnames para monitorar
NODES=("8.8.8.8" "192.168.1.1" "google.com")
# Caminho para o arquivo de log
LOG_FILE="/var/log/monitor_rede.log"

# Cria o arquivo de log se não existir e ajusta permissões
if [ ! -f "$LOG_FILE" ]; then
    touch "$LOG_FILE"
    chmod 644 "$LOG_FILE"
fi

echo "--- Iniciando Verificação: $(date) ---"

for IP in "${NODES[@]}"
do
    # Tenta 2 pings rápidos
    if ping -c 2 -W 2 "$IP" > /dev/null 2>&1; then
        STATUS="UP"
    else
        # Se falhar, aguarda 5 segundos e tenta uma última vez (Double-check)
        sleep 5
        if ping -c 2 -W 2 "$IP" > /dev/null 2>&1; then
            STATUS="UP (Instável)"
        else
            STATUS="DOWN"
        fi
    fi

    # Gera a linha de log: [DATA HORA] [IP] [STATUS]
    LOG_ENTRY="$(date '+%Y-%m-%d %H:%M:%S') | Node: $IP | Status: $STATUS"
    echo "$LOG_ENTRY"
    echo "$LOG_ENTRY" >> "$LOG_FILE"
done
