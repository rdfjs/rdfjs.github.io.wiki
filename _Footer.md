apiVersion: apps.gitlab.com/v1beta2
 kind: Runner
 metadata:
   name: dev
 spec:
   gitlabUrl: https://gitlab.example.com
   token: gitlab-runner-secret
   ca: custom-tls-ca