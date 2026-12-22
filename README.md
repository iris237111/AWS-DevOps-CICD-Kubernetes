# SoundWave | AWS DevOps and Kubernetes

SoundWave is a Flask music application used to demonstrate a two-node K3s deployment on AWS. Terraform defines EC2 instances, Ansible installs K3s, and Kubernetes runs two replicas behind a NodePort service.

## Run the app locally

From the repository root, with a Python virtual environment active:

~~~sh
python -m pip install -r app/requirements.txt
python -m pytest app/test_app.py
python app/app.py
~~~

Open [SoundWave](http://localhost:5000/) or [browse the catalog](http://localhost:5000/browse). The API exposes health and metadata at /health and /info, with catalog endpoints under /api.

### Docker

~~~sh
docker build -t devops-api .
docker run --rm -p 127.0.0.1:5000:5000 devops-api
~~~

## Infrastructure and delivery

| Directory | Purpose |
| --- | --- |
| [terraform](terraform/) | Ubuntu EC2 server and worker, security group and IP outputs in eu-west-3 |
| [ansible](ansible/) | Server installation and worker enrollment over the private network |
| [k8s](k8s/) | Deployment and NodePort service for the Flask container |
| [.github/workflows](.github/workflows/) | Application tests, Docker Hub publication, Terraform validation and deployment over SSH |

## Before running a cloud deployment

This is a teaching project. Review the infrastructure before provisioning any resources. The original security group permits internet-wide access to SSH, cluster ports and the NodePort range. Restrict administration to trusted sources and cluster traffic to the nodes. AWS resources may incur charges.

- Review the EC2 key pair and region in terraform/main.tf. Keep private keys, local inventory and Terraform state outside version control.
- Copy ansible/inventory.ini.example to ansible/inventory.ini and replace the placeholders with the corresponding Terraform outputs and local SSH key path.
- The GitHub Actions workflow runs manually against an existing cluster. It validates Terraform but does not provision infrastructure. Set the Docker Hub image namespace in both the workflow and the deployment manifest to an account you control.
- The workflow expects DOCKER_USERNAME, DOCKER_PASSWORD, SSH_PRIVATE_KEY and MASTER_IP as GitHub Actions secrets. Configure trusted SSH host keys before using the deployment steps, which currently disable host verification.
