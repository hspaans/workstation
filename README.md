# workstation

## Description

This project is to create a workstation for a developer. It will install the following tools:

- Git
- Python
- VSCode
- Docker

## Usage

Prepare the environment

```bash
python -m venv .venv  # Create a virtual environment
source .venv/bin/activate  # Activate the virtual environment
python -m pip install -r requirements.txt  # Install the requirements
```

Dry Run the playbook

```bash
ansible-playbook --check -K -i inventory.yml site.yml  # Dry Run the playbook
```

Run the playbook

```bash
ansible-playbook -K -i inventory.yml site.yml  # Run the playbook
```
