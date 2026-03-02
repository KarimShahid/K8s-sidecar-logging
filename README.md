# Multi-Container Pod: Web Server + Log Shipper Sidecar

## Architecture

```
┌───────────────────────────────────────────────────────────┐
│                      POD                                  │
│                                                           │
│  ┌──────────────┐    /var/log/nginx   ┌────────────────┐  │
│  │  web-server  │ ─── (emptyDir) ──▶  │  log-shipper   │  │
│  │   (nginx)    │   writes access.log │   (busybox)    │  │
│  │              │                     │  tails & ships │  │
│  └──────┬───────┘                     └────────────────┘  │
│         │ :80                                             │
└─────────┼─────────────────────────────────────────────────┘
          │
     [ Service ]
          │
      HTTP traffic
```

**Key insight:** Both containers run in the same network namespace (share `localhost`) and can share volumes. The sidecar has no knowledge of the app internals — it just watches a file path.

---

## File Structure

```
k8s-sidecar-pod/
├── 01-namespace.yaml       # Isolates the demo
├── 02-configmaps.yaml      # nginx.conf, index.html, ship-logs.sh
├── 03-pod.yaml             # The multi-container Pod (main file)
└── 04-service.yaml         # ClusterIP to reach the web server
```

---

## Quick Start

### 1. Apply all manifests
```bash
kubectl apply -f 01-namespace.yaml
kubectl apply -f 02-configmaps.yaml
kubectl apply -f 03-pod.yaml
kubectl apply -f 04-service.yaml

# Or apply the whole folder at once:
kubectl apply -f .
```

### 2. Watch the Pod come up
```bash
kubectl get pod -n sidecar-demo -w
# You should see: init-log-dir complete, then both containers Running
```

### 3. Generate some web traffic
```bash
# Port-forward the service to your laptop
kubectl port-forward -n sidecar-demo pod/web-with-log-shipper 8080:80

# In another terminal, hit the server a few times
curl http://localhost:8080/
curl http://localhost:8080/health
curl http://localhost:8080/nonexistent   # generates a 404 in the logs
```

### 4. Watch the sidecar ship the logs
```bash
# Follow the log-shipper container's output
kubectl logs -n sidecar-demo web-with-log-shipper -c log-shipper -f

# Expected output:
# [log-shipper] Starting. Watching: /var/log/nginx/access.log
# [log-shipper] Log file found. Tailing...
# [log-shipper] [2024-01-15T10:23:01Z] SHIPPED → 127.0.0.1 - - [15/Jan/2024:10:23:01 +0000] "GET / HTTP/1.1" 200 512
```

### 5. Inspect the web server logs separately
```bash
kubectl logs -n sidecar-demo web-with-log-shipper -c web-server
```

### 6. Exec into a container to inspect the shared volume
```bash
# From the web-server side (shows it writing)
kubectl exec -n sidecar-demo web-with-log-shipper -c web-server -- tail /var/log/nginx/access.log

# From the sidecar side (shows it reading)
kubectl exec -n sidecar-demo web-with-log-shipper -c log-shipper -- ls -la /var/log/nginx/
```

---

## Key Concepts Explained

### emptyDir Volume
```yaml
volumes:
  - name: shared-logs
    emptyDir: {}
```
- Created when the Pod is scheduled onto a node
- Starts completely empty
- Both containers can read/write (or you can set `readOnly: true` per container)
- **Deleted permanently** when the Pod is removed — it is ephemeral by design
- For persistence, swap `emptyDir` for a `PersistentVolumeClaim`

### The Sidecar Pattern
The sidecar runs alongside the main container without modifying it. Classic uses:
- **Log shipping** (this demo) — Fluentd, Filebeat, Promtail
- **Proxy/mesh** — Envoy in Istio injects as a sidecar
- **Config sync** — git-sync pulls config files into a shared volume
- **TLS termination** — nginx or Envoy sidecar handles certs

### Why not just log inside the main container?
Separation of concerns. The application team owns `web-server`. The platform team owns the log shipping policy. Neither needs to touch the other's code.

---

## Cleanup
```bash
kubectl delete namespace sidecar-demo
# This removes the namespace and everything inside it
```

---

## Next Steps / Variations

| Idea | How |
|---|---|
| Use real Fluentd | Replace `log-shipper` image with `fluent/fluentd:v1.16` and mount a Fluentd ConfigMap |
| Ship to Loki | Set `LOG_DESTINATION=loki` and update the script to POST to Loki's push API |
| Add Prometheus metrics | Add a third container: `prom/node-exporter` as another sidecar |
| Make it a Deployment | Wrap the Pod spec in a `Deployment` for rolling updates and replicas |
| Persistent logs | Replace `emptyDir` with a PVC so logs survive Pod restarts |
