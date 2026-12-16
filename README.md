# Django GitOps — lesson-8-9

Jenkins builds the Django source and commits image.repository/image.tag in
`charts/django-app/values.yaml` to `main`. Argo CD watches this path and automatically
syncs the deployment into the `lesson-8-9` namespace (release `notes`).

Source, Terraform and Jenkinsfile:
https://github.com/dezzlly/linux-administration-homework/tree/lesson-8-9

Do not store credentials in this repository. Create `django-secrets` in Kubernetes.
The database uses emptyDir for this short-lived homework stand; deleting its pod loses notes.
