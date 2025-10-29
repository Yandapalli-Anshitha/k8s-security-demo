# Kubernetes Security & Access Management Example

## Structure

```
.
├── deployment.yaml
├── service.yaml
├── secret.yaml
├── networkpolicy.yaml
└── rbac/
    ├── role.yaml
    ├── rolebinding.yaml
    ├── clusterrole.yaml
    └── clusterrolebinding.yaml
```

## Usage

### 1. Apply RBAC Manifests
```sh
kubectl apply -f rbac/
```

### 2. Apply Secrets
```sh
kubectl apply -f secret.yaml
```

### 3. Deploy Application
```sh
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

### 4. Apply Network Policy
```sh
kubectl apply -f networkpolicy.yaml
```

## Notes

- **Role/RoleBinding**: Grants pod read access to `dev-user` in the default namespace.
- **ClusterRole/ClusterRoleBinding**: Grants namespace read access to `admin-user` cluster-wide.
- **Secret**: Used by the NGINX pod as environment variables.
- **NetworkPolicy**: Restricts ingress and egress to pods with `access: "true"` label.

---