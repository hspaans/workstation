# workstation

## Description

This project is to create a workstation for a developer. It will install the following tools:

- Git
- Python
- VSCode
- Docker

## Usage

Prepare the environment:

```bash
$ python -m venv .venv  # Create a virtual environment
$ source .venv/bin/activate  # Activate the virtual environment
$ python -m pip install -r requirements.txt  # Install the requirements
```

Run the playbook:

```bash
$ ansible-playbook -K -i inventory.yml site.yml  # Run the playbook
```
