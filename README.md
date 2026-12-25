# Database credentials

The `product`, `user`, `order`, and `payment` services each require
`secret.DB_USERNAME` and `secret.DB_PASSWORD` values. Supply them through a
protected values file or your deployment system's secret-value mechanism; do
not commit plaintext credentials to this repository. Helm rendering fails
with a service-specific message when either value is missing.