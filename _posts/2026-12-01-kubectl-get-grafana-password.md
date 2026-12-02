# How to retrive the default Grafana Password

## Get the name of the secret

```
jack@rhel-admin-01:~/src/homelab$ kubectl get secret -n grafana
NAME      TYPE     DATA   AGE
grafana   Opaque   3      3h45m
```

## Then use this command to pull the contents

```
jack@rhel-admin-01:~/src/homelab$ kubectl get secret grafana \
  -n grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d

echo
```

Will produce the base64 formated password.
