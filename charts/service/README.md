# Service chart

## Horizontal Pod Autoscaler

When `autoscaling.enabled` is true, you can set `autoscaling.behavior` to the
Kubernetes `autoscaling/v2` rules for `scaleUp`, `scaleDown`, or both. Omit
the option or leave it empty to keep the Kubernetes defaults.

For example, add this to an existing autoscaling configuration to remove at
most one pod every 15 seconds while keeping the default scale-up rules.

```yaml
autoscaling:
  behavior:
    scaleDown:
      policies:
        - type: Pods
          value: 1
          periodSeconds: 15
```

KEDA uses the separate `keda.advanced.behavior` setting.
