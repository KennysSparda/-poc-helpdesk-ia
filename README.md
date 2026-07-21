# PoC Helpdesk IA — Motor de IA Local & Orquestração

Infraestrutura de alta performance da Prova de Conceito (PoC) do **Helpdesk AI**. Executa em uma máquina dedicada com aceleração de hardware (GPU NVIDIA) via Docker, orquestrando **Ollama** (inferência local) e **n8n** (automação), e se comunica de forma segura com o backend da aplicação (Laravel) através de uma rede privada **ZeroTier**.

## 🚀 Arquitetura do Ambiente

- **Ollama** — roda os modelos de linguagem locais (`llama3.1`) com aceleração total por hardware (CUDA/GPU), garantindo inferência rápida e privacidade total dos dados dos clientes (nenhum dado trafega para APIs externas).
- **n8n** — orquestrador de automação. Escuta o webhook disparado pela API Laravel na criação de um chamado, envia o contexto para o Ollama, e devolve o rascunho de resposta técnica gerado de volta para a API via `PUT`.
- **ZeroTier** — VPN mesh que conecta a máquina da GPU ao ambiente de desenvolvimento (notebook/API), sem expor nada na internet pública.

O ganho de eficiência aqui não é só "ter uma GPU" — é o driver da NVIDIA ficando **descarregado por padrão** e sendo carregado sob demanda apenas quando o ecossistema de IA precisa rodar (ver seção [GPU sob demanda](#-gpu-sob-demanda-liga-desliga)).

## 🛠️ Pré-requisitos (Host: Arch Linux)

Para que os containers enxerguem a GPU, o host precisa ter:

1. **Driver DKMS da NVIDIA** (compila contra o kernel em uso, inclusive kernels não-padrão):
   ```bash
   sudo pacman -S nvidia-open-dkms dkms linux-headers
   sudo dkms autoinstall
   sudo mkinitcpio -P
   ```
   > Use `nvidia-open-dkms` para GPUs Turing/Ampere/Ada em diante (séries RTX 20xx+). Confirme com `dkms status` que o módulo foi compilado (`installed`) antes de seguir.

2. **Docker** e o plugin **Compose** (integrado, `docker compose`, sem hífen):
   ```bash
   sudo pacman -S docker docker-compose
   sudo systemctl enable --now docker
   ```

3. **NVIDIA Container Toolkit**, para o Docker conseguir repassar a GPU aos containers:
   ```bash
   yay -S nvidia-container-toolkit
   sudo nvidia-ctk runtime configure --runtime=docker
   sudo systemctl restart docker
   sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
   ```

4. Validação rápida (sem depender do compose ainda):
   ```bash
   docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
   ```
   Se a tabela da GPU aparecer aqui dentro do container, o pipeline está saudável.

## 🔌 GPU sob demanda (liga/desliga)

Por padrão, o driver **não carrega no boot** — a GPU fica inativa até que o ecossistema de IA seja explicitamente iniciado. Isso é feito bloqueando o carregamento automático do módulo:

```bash
sudo tee /etc/modprobe.d/blacklist-nvidia-boot.conf <<'EOF'
blacklist nvidia
blacklist nvidia_drm
blacklist nvidia_modeset
blacklist nvidia_uvm
EOF

sudo mkinitcpio -P
```

Dois scripts (`~/bin/ai-up` e `~/bin/ai-down`) cuidam de carregar/descarregar o módulo e subir/derrubar os containers juntos:

```bash
#!/bin/bash
# ~/bin/ai-up
set -e
sudo modprobe nvidia
sudo modprobe nvidia_uvm
sudo modprobe nvidia_modeset
sudo modprobe nvidia_drm
docker compose up -d
nvidia-smi
```

```bash
#!/bin/bash
# ~/bin/ai-down
set -e
docker compose down
sudo modprobe -r nvidia_drm || true
sudo modprobe -r nvidia_modeset || true
sudo modprobe -r nvidia_uvm || true
sudo modprobe -r nvidia || true
lsmod | grep nvidia || echo "GPU liberada."
```

```bash
chmod +x ~/bin/ai-up ~/bin/ai-down
```

## 📦 `docker-compose.yml`

```yaml
services:
  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    restart: unless-stopped

  n8n:
    image: n8nio/n8n:latest
    container_name: n8n
    ports:
      - "5678:5678"
    environment:
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
      - N8N_SECURE_COOKIE=false
    volumes:
      - n8n_data:/home/node/.n8n
    restart: unless-stopped

volumes:
  ollama_data:
  n8n_data:
```

> `N8N_SECURE_COOKIE=false` é necessário porque o painel é acessado via IP (LAN/ZeroTier) em vez de `localhost` ou HTTPS. Aceitável para ambiente interno; se este serviço for exposto além da rede privada, prefira colocar um reverse proxy com TLS (Caddy/Traefik) na frente em vez de manter essa flag.

Crie o arquivo `.env` na raiz com uma chave de criptografia real antes de subir:

```bash
echo "N8N_ENCRYPTION_KEY=$(openssl rand -hex 32)" > .env
```

## ⚙️ Como subir o ambiente

```bash
ai-up
```

Isso carrega os módulos da GPU e sobe os dois containers. Alternativa manual (sem o script, presumindo módulo já carregado):

```bash
docker compose up -d
docker compose logs -f
```

Para desligar tudo e liberar a GPU:

```bash
ai-down
```

## 🧪 Testando o Ollama diretamente

```bash
docker exec -it ollama ollama pull llama3.1
```

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.1",
  "prompt": "diga um dos princípios do clean code",
  "stream": false
}'
```

## 📊 Monitorando a GPU durante a inferência

O `nvidia-smi` padrão amostra 1x por segundo — inferências curtas (< 1s) podem não aparecer. Para observação em tempo real, use:

```bash
nvidia-smi dmon -s ucvmet -d 1
```

ou, para uma visão tipo `htop`:

```bash
sudo pacman -S nvtop
nvtop
```

> Nota de hardware: em algumas placas desktop (ex.: RTX 40xx), o campo `Pwr:Usage` do `nvidia-smi` aparece como `N/A` mesmo com `persistence mode` ativado (`sudo nvidia-smi -pm 1`). Isso é limitação do sensor/driver dessa classe de placa, não um erro de configuração — utilização (SM/MEM %), temperatura e VRAM continuam confiáveis.

## 🔗 Integração com o n8n

Os containers compartilham a mesma rede Docker (`<projeto>_default`), então dentro dos workflows do n8n o Ollama é acessado pelo **nome do serviço**, não por `localhost`:

```
http://ollama:11434/api/generate
```

Fluxo atual do workflow `gerar-rascunho`:

1. **Webhook** — recebe o `POST` disparado pela API Laravel na criação de um chamado (`id`, `titulo`, `descricao_cliente`).
2. **HTTP Request → Ollama** — monta o prompt injetando os dados do chamado e chama `http://ollama:11434/api/generate`.
3. **HTTP Request → Laravel** — faz `PUT` de volta para `/api/tickets/{id}` no backend, gravando o `rascunho_ia` gerado.

## 🔒 Rede e segurança

- Toda comunicação entre a máquina da GPU e o backend Laravel passa pela rede privada do **ZeroTier**, sem exposição direta à internet.
- A rota `PUT /api/tickets/{id}` no Laravel ainda não possui autenticação — aceitável para esta PoC, mas antes de qualquer uso além de demonstração, recomenda-se um token compartilhado (`Authorization: Bearer <token>`) validado via middleware, já que o tráfego roda em rede "privada" mas não autenticada.
- Confirme o IP ZeroTier da máquina com:
  ```bash
  sudo zerotier-cli listnetworks
  ip addr show | grep zt
  ```

## 🗺️ Contexto do projeto

Este repositório é a camada de infraestrutura (**Fase 3/4**) de uma PoC maior de Helpdesk com IA assistida (human-in-the-loop):

- **Fase 1** — API REST em Laravel + PostgreSQL (`tickets`: criação, listagem, atualização via webhook de retorno).
- **Fase 2** — Frontend em Vue.js + Vite + TailwindCSS, com visão dupla (Cliente / Agente) e painel de revisão do rascunho gerado pela IA.
- **Fase 3/4 (este repositório)** — Motor de IA local acelerado por GPU + orquestração via n8n + ponte segura via ZeroTier.

O objetivo é que a IA nunca responda diretamente ao cliente: ela gera um rascunho técnico, um atendente humano revisa e valida antes do envio.
