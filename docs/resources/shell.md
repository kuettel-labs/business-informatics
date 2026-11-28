# Shell-Befehle

## Hardware

| Befehl | Beschreibung |
|---|---|
| `sudo lshw -short` | Zeigt eine kompakte Übersicht der Hardwarekomponenten und ihrer Verbindungen an. |
| `inxi -Fxz` | Zeigt detaillierte System- und Hardwareinformationen an und blendet mit `-z` sensible Kennungen aus. |
| `lscpu` | Zeigt Architektur, CPU-Modell, Anzahl der Kerne und weitere Prozessorinformationen an. |
| `free -h` | Zeigt Arbeitsspeicher- und Swap-Nutzung in gut lesbaren Einheiten an. |
| `lspci \| grep -i nvidia` | Filtert die Liste der PCI-Geräte nach NVIDIA-Komponenten. |
| `lspci \| grep -i -E "vga\|3d\|nvidia"` | Filtert PCI-Geräte nach VGA-, 3D- oder NVIDIA-bezogenen Einträgen. |
| `nvidia-smi` | Zeigt Status, Auslastung, Speicher und weitere Informationen zu NVIDIA-Grafikkarten und Treibern an. |
| `watch -n 1 nvidia-smi` | Aktualisiert die NVIDIA-GPU-Statusübersicht fortlaufend im Sekundentakt. |
| `nvidia-smi pmon -s um` | Überwacht Prozesse auf NVIDIA-GPUs und zeigt deren GPU- und Speicher-Auslastung an. |
| `nvidia-smi --query-compute-apps=pid,process_name,used_memory --format=csv` | Listet laufende GPU-Berechnungsprozesse mit Prozess-ID, Programmname und belegtem GPU-Speicher als CSV auf. |
| `fuser -v /dev/nvidia*` | Zeigt Prozesse an, die NVIDIA-Gerätedateien geöffnet haben oder verwenden. |

## Speichergeräte

| Befehl | Beschreibung |
|---|---|
| `lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT` | Listet Blockgeräte mit Name, Grösse, Typ, Dateisystem und Einhängepunkt auf. |
| `df -h` | Zeigt belegten und verfügbaren Speicherplatz der eingehängten Dateisysteme in gut lesbaren Einheiten an. |

## Treiber

| Befehl | Beschreibung |
|---|---|
| `dkms status` | Zeigt den Installations- und Build-Status von über DKMS verwalteten Kernelmodulen an. |
| `lsmod \| grep nvidia` | Filtert die geladenen Kernelmodule nach NVIDIA-Modulen. |
| `ubuntu-drivers devices` | Listet erkannte Hardwaregeräte und die von Ubuntu empfohlenen Treiber auf. |
| `apt install -y nvidia-driver-580[-server]` | Installiert den NVIDIA-Grafikkartentreiber der Serie 580 inklusive Abhängigkeiten. Für ein Headless-System ohne angeschlossenen Monitor kann stattdessen `nvidia-driver-580-server` verwendet werden. |
| `ls -l /etc/apt/sources.list.d/nvidia-container-toolkit.list /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg` | Prüft, ob die NVIDIA-APT-Quellendatei und der zugehörige Schlüsselbund existieren und zeigt ihre Dateiinformationen an. |

## Prozesse

| Befehl | Beschreibung |
|---|---|
| `ps -p $$ -o comm=` | Zeigt den Namen des aktuellen Shell-Prozesses an. |

## Shell

| Befehl | Beschreibung |
|---|---|
| `echo "$SHELL"` | Zeigt den Pfad der konfigurierten Standard-Shell des Benutzers an. |

## Systeminformationen

| Befehl | Beschreibung |
|---|---|
| `lsb_release -a && uname -r` | Zeigt Informationen zur Linux-Distribution und anschliessend die Version des aktuell laufenden Kernels an. |

## Installation

| Befehl | Beschreibung |
|---|---|
| `curl -fsSL https://ollama.com/install.sh \| sh` | Lädt das Ollama-Installationsskript herunter und führt es aus. |
| `apt install -y nvidia-container-toolkit` | Installiert das NVIDIA Container Toolkit einschließlich aller Abhängigkeiten. |
| `apt update` | Aktualisiert die Paketlisten der konfigurierten Softwarequellen. |

## Docker

### Installation und Dienstverwaltung

| Befehl | Beschreibung |
|---|---|
| `apt install -y docker.io` | Installiert Docker Engine aus den Ubuntu-Paketquellen inklusive der benötigten Abhängigkeiten. |
| `systemctl enable --now docker` | Aktiviert den Docker-Dienst beim Systemstart und startet ihn unmittelbar. |
| `systemctl restart docker` | Startet den Docker-Dienst neu. |

### Benutzerberechtigungen

| Befehl | Beschreibung |
|---|---|
| `sudo usermod -aG docker $USER` | Fügt den aktuellen Benutzer der Docker-Gruppe hinzu. |
| `newgrp docker` | Aktiviert die Docker-Gruppenmitgliedschaft in der aktuellen Sitzung, damit Docker-Befehle ohne `sudo` ausgeführt werden können. |

### GPU-Konfiguration und -Tests

| Befehl | Beschreibung |
|---|---|
| `nvidia-ctk runtime configure --runtime=docker` | Konfiguriert Docker so, dass NVIDIA-GPUs über die NVIDIA Container Runtime bereitgestellt werden. |
| `docker info \| grep -i nvidia` | Prüft die Docker-Daemoninformationen und filtert NVIDIA-bezogene Einträge heraus. |
| `docker run --rm --gpus all nvidia/cuda:12.6.0-base-ubuntu24.04 nvidia-smi` | Testet den GPU-Zugriff in einem Container. Die Ausgabe enthält die Statusübersicht der **NVIDIA T1000 8GB** mit dem Treiber `580.178.04`. |

### Ollama

| Befehl | Beschreibung |
|---|---|
| `docker run -d --gpus=all -v ollama:/root/.ollama -p 11434:11434 --name ollama --restart unless-stopped ollama/ollama` | Startet Ollama als Container mit allen GPUs, einem persistenten Datenvolume, Portfreigabe und automatischem Neustart. |
| `docker stop ollama` | Stoppt den laufenden Ollama-Container vor dem Neuerstellen. |
| `docker rm ollama` | Entfernt den gestoppten Ollama-Container; das benannte Volume `ollama` mit den Modelldaten bleibt bestehen. |
| `docker run -d --runtime=nvidia --gpus=all -v ollama:/root/.ollama -p 11434:11434 --name ollama --restart unless-stopped ollama/ollama` | Erstellt den Ollama-Container mit NVIDIA-GPU-Zugriff neu und bindet das persistente Datenvolume sowie Port 11434 ein. |
| `http://localhost:11434/` | Prüft im Browser, ob der Ollama-Dienst lokal erreichbar ist. |
| `curl -s http://localhost:11434/api/tags` | Ruft die Ollama-API auf, um die lokal verfügbaren Modelle als JSON abzurufen. |
| `docker exec -it ollama ollama run qwen2.5:7b` | Startet das Modell `qwen2.5:7b` interaktiv innerhalb des laufenden Ollama-Containers. |
| `docker exec ollama ollama run qwen2.5:7b "Give me a one-sentence test response."` | Sendet dem Modell eine kurze Testanfrage und gibt seine Antwort aus. |
| `docker exec -it ollama ollama pull qwen2.5:7b` | Lädt das Modell `qwen2.5:7b` in den laufenden Ollama-Container herunter und speichert es im Ollama-Modellbestand. |
| `docker exec ollama ollama list` | Listet die im Ollama-Container verfügbaren Modelle auf. |
| `docker exec ollama ollama ps` | Zeigt die aktuell von Ollama geladenen Modelle und deren Laufzeitinformationen an. |
| `docker logs ollama \| grep -i nvidia` | Durchsucht die Ollama-Container-Logs nach NVIDIA-bezogenen Meldungen. |
| `docker logs ollama \| grep -i -E "gpu\|cuda\|nvidia\|t1000\|library"` | Filtert Ollama-Logs nach GPU-, CUDA-, NVIDIA-, T1000- oder Bibliotheksmeldungen. |
| `sudo docker logs ollama \| grep -i -E "gpu\|cuda\|nvidia\|t1000\|library\|compute"` | Durchsucht die Ollama-Logs mit Administratorrechten nach GPU-, CUDA-, NVIDIA-, T1000-, Bibliotheks- oder Compute-Meldungen. |

### Open WebUI

| Befehl | Beschreibung |
|---|---|
| `docker run -d   --name open-webui   --network ai-net   --ulimit nofile=65536:65536   -p 3000:8080   -v open-webui:/app/backend/data   --restart unless-stopped   ghcr.io/open-webui/open-webui:main` | Startet Open WebUI als Container, verbindet es mit dem Host über `host.docker.internal`, speichert Daten persistent und veröffentlicht die Oberfläche auf Port 3000. |
| `docker exec open-webui curl -s http://host.docker.internal:11434/api/tags` | Prüft aus dem Open-WebUI-Container die Verbindung zur Ollama-API auf dem Host und ruft die verfügbaren Modelle ab. |
| `docker logs -f open-webui` | Zeigt die Open-WebUI-Logs live an und bleibt für neue Logeinträge aktiv. |

### Container und Netzwerke

| Befehl | Beschreibung |
|---|---|
| `docker ps` | Listet aktuell laufende Docker-Container mit ID, Name, Status und veröffentlichten Ports auf. |
| `docker network inspect bridge --format '{{range .IPAM.Config}}{{.Gateway}}{{end}}'` | Gibt die Gateway-IP-Adresse des Docker-Bridge-Netzwerks aus. |
| `sudo docker network create ai-net` | Erstellt ein benutzerdefiniertes Docker-Netzwerk namens `ai-net`. |
| `sudo docker network connect ai-net ollama` | Verbindet den (neu erstellten) Ollama-Container mit dem Docker-Netzwerk `ai-net`. |
| `sudo docker network connect ai-net open-webui` | Verbindet den laufenden Open WebUI-Container mit dem Docker-Netzwerk `ai-net`. |
