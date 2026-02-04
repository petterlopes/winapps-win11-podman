# Guia de Backup e Restore — WinApps (Podman + Windows 11)

Backup e restauração do ambiente **WinApps** (container Windows 11 via Podman Compose) entre dispositivos.

---

## Visão geral

| Item | Descrição |
|------|------------|
| **Volume `data`** | Disco da VM Windows 11 (~64G), estado da VM (o essencial) |
| **compose.yaml** | Definição do projeto em `~/.config/winapps/` |
| **win11custom.iso** | ISO customizado (opcional) |
| **oem** | Pasta `./oem` do compose (opcional) |

O mount `${HOME}:/shared` não precisa de backup; no destino usa o HOME do usuário local.

---

## Pré-requisitos

- Podman e Podman Compose instalados (origem e destino).
- No destino: suporte a KVM se for rodar a VM (`/dev/kvm`).
- Espaço em disco suficiente para o backup (o volume comprimido pode ser grande).

---

## 1. Backup (dispositivo origem — ex.: i9rhel)

### 1.1 Definir diretório de backup

Exemplo em disco montado (SSD930):

```bash
BACKUP_DIR=/run/media/petterlopes/SSD930/ISO/win11podman
mkdir -p "$BACKUP_DIR"
```

### 1.2 Parar o ambiente

```bash
podman compose -f ~/.config/winapps/compose.yaml down
```

### 1.3 Exportar o volume da VM (Windows 11)

O volume nomeado no projeto `winapps` é `winapps_data`.

```bash
podman run --rm \
  -v winapps_data:/data:ro \
  -v "$BACKUP_DIR":/backup \
  alpine tar czf /backup/winapps-data.tar.gz -C /data .
```

### 1.4 Copiar compose e arquivos opcionais

```bash
cp ~/.config/winapps/compose.yaml "$BACKUP_DIR/"
[ -f ~/.config/winapps/win11custom.iso ] && cp ~/.config/winapps/win11custom.iso "$BACKUP_DIR/"
[ -d ~/.config/winapps/oem ] && cp -a ~/.config/winapps/oem "$BACKUP_DIR/"
```

### 1.5 (Opcional) Subir novamente no dispositivo origem

```bash
podman compose -f ~/.config/winapps/compose.yaml up -d
```

---

## 2. Transferir o backup para outro dispositivo

### 2.1 Via SCP (destino = outro PC, pasta “Arquivos”)

No **PC de destino** (onde está montado `/run/media/petterlopes/Arquivos/`):

```bash
mkdir -p /run/media/petterlopes/Arquivos/win11podman
scp -r petterlopes@i9rhel:/run/media/petterlopes/SSD930/ISO/win11podman/* /run/media/petterlopes/Arquivos/win11podman/
```

Ou copiar a pasta inteira:

```bash
scp -r petterlopes@i9rhel:/run/media/petterlopes/SSD930/ISO/win11podman /run/media/petterlopes/Arquivos/
```

### 2.2 Via rsync (recomendado para arquivos grandes; mostra progresso e permite retomar)

No **PC de destino**:

```bash
rsync -avP petterlopes@i9rhel:/run/media/petterlopes/SSD930/ISO/win11podman/ /run/media/petterlopes/Arquivos/win11podman/
```

Ajuste `i9rhel` e os caminhos se o backup estiver em outro host ou caminho.

---

## 3. Restore (dispositivo destino)

### 3.1 Colocar o backup acessível

Se você transferiu para outro PC, use o caminho onde está o backup (ex.: `/run/media/petterlopes/Arquivos/win11podman`). Defina:

```bash
BACKUP_DIR=/run/media/petterlopes/Arquivos/win11podman   # ajuste se necessário
```

### 3.2 Criar estrutura do WinApps

```bash
mkdir -p ~/.config/winapps
cp "$BACKUP_DIR/compose.yaml" ~/.config/winapps/
[ -f "$BACKUP_DIR/win11custom.iso" ] && cp "$BACKUP_DIR/win11custom.iso" ~/.config/winapps/
[ -d "$BACKUP_DIR/oem" ] && cp -a "$BACKUP_DIR/oem" ~/.config/winapps/
```

### 3.3 Criar volume e restaurar o disco da VM

```bash
podman volume create winapps_data
podman run --rm \
  -v winapps_data:/data \
  -v "$BACKUP_DIR":/backup \
  alpine sh -c 'cd /data && tar xzf /backup/winapps-data.tar.gz'
```

### 3.4 Ajustar usuário/senha (recomendado)

O `compose.yaml` pode conter senha em texto claro. No destino, use variável de ambiente:

1. Crie `~/.config/winapps/.env`:

   ```bash
   WINAPPS_PASSWORD=sua_senha_aqui
   ```

2. No `compose.yaml`, troque a linha do `PASSWORD` por:

   ```yaml
   PASSWORD: "${WINAPPS_PASSWORD}"
   ```

Ajuste também `USERNAME` no compose se o usuário Windows for outro.

### 3.5 Subir o ambiente

```bash
podman compose -f ~/.config/winapps/compose.yaml up -d
```

### 3.6 Acessar

- **RDP:** `127.0.0.1:3388` (ou IP do host na porta 3388).
- **VNC (web):** `http://127.0.0.1:8006`.

---

## 4. Resumo rápido

| Fase | Comando principal |
|------|-------------------|
| **Backup** | `podman compose down` → exportar volume `winapps_data` para `winapps-data.tar.gz` → copiar `compose.yaml` (+ ISO/oem) para `BACKUP_DIR` |
| **Transferir** | `scp -r` ou `rsync -avP` do host de origem para o destino (ex.: `/run/media/petterlopes/Arquivos/win11podman`) |
| **Restore** | Copiar compose/opcionais para `~/.config/winapps/` → criar volume `winapps_data` → extrair `winapps-data.tar.gz` no volume → `podman compose up -d` |

---

## 5. Caminhos de referência

- **Compose:** `~/.config/winapps/compose.yaml`
- **Backup no i9rhel:** `/run/media/petterlopes/SSD930/ISO/win11podman`
- **Backup no outro PC (ex.):** `/run/media/petterlopes/Arquivos/win11podman`
- **Volume Podman:** `winapps_data` (projeto `winapps` + volume `data`)
