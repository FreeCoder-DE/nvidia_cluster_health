# NVIDIA GPU-Cluster & Home-Lab Health-Monitor (Bash)

Ein automatisiertes System- und GPU-Monitoring-Skript in **Linux Bash**, das Server-Nodes für KI-Workloads (`CUDA` / `PyTorch`) auf Uptime, Arbeitsspeicher, GPU-Temperatur, VRAM-Auslastung und freien Festplattenspeicher prüft.

## Features
- **Hardware- & System-Check:** Liest System-Laufzeit (`uptime`), CPU-Kerne (`nproc`) und freien RAM (`free -h`) aus.
- **NVIDIA GPU-Diagnose (`nvidia-smi`):** Prüft Temperatur und VRAM-Belegung der Grafikkarten – inklusive automatischem Simulations-Modus für Systeme ohne dedizierte GPU.
- **Speicherplatz-Wächter (`df`):** Warnt automatisch, wenn weniger als 20 GB freier Speicher für neue KI-Checkpoints und Datensätze übrig sind.
- **Automatisches Logging:** Speichert jeden System-Check mit Zeitstempel in der Datei `cluster_health.log`.

## Ausführen
```bash
chmod +x nvidia_cluster_health.sh
./nvidia_cluster_health.sh
```
