# Description of Workflow

<img width="800s" alt="image" src="https://user-images.githubusercontent.com/48688085/212743260-51134571-592f-49d0-bc2a-14b5cdfb6cd8.png">

In the heart of the CI pipeline is the Github Workflow. On every push or pull request the code gets automatically testet and linted in parallel. The linting process is done via _Black_ and _Flake8_ and the testing is done via _pytest_. In case of an error the actor (user who triggered the workflow) will be notified via e-mail. Furthermore we leverage github releases to automatically deploy the new state of the application via docker and use repository dispatches to change the image version in the respective configuration repositories.

# How to Github Workflow

1. Instructions

   * create a code repository ```e-arts```
   * create 2 configuration repositories ```e-arts-prod``` and ```e-arts-staging```

2. Setup of code repository ```e-arts```

* create file ```main.py```

```python
from flask import Flask

app = Flask(__name__)


@app.route("/")
def index():
    return "Hello Release! Updated by Jakob."

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=3000)
```

* create ```requirement.txt```

```txt
click==8.1.3
Flask==2.2.2
importlib-metadata==6.0.0
itsdangerous==2.1.2
Jinja2==3.1.2
MarkupSafe==2.1.1
Werkzeug==2.2.2
zipp==3.11.0
```

* create dummy testing file under ```test/test.py```

```python
def plus(x: int, y: int) -> int:
    return x + y

def test_plus():
    assert plus(2, 1) == 3
```

* create Dockerfile

```Dockerfile
FROM python:3.8-alpine

COPY ./requirements.txt /app/requirements.txt

WORKDIR /app

RUN pip install -r requirements.txt

COPY main.py /app

ENTRYPOINT [ "python" ]

CMD ["main.py" ]
```

3. Setup of configuration repositories ```e-arts-prod``` and ```e-arts-staging```

4. Testing and triggering the Github pipeline






1. Instruction

```yaml
on:
  # Triggers the workflow (linting and testing) on push or pull request events for all branches
  push:
    branches:
        - "**"
  pull_request:
    branches:  
        - "**"
  release:
    types: [published]
```


2. Linting job

```yaml
lint_code:
    name: Code linting
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3
        
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: 3.8
      
      - name: Install requirement txt
        run: pip install -r requirements.txt
          
      - name: Install Linting frameworks
        run: pip install black flake8

      # execute Flake8 on the root folder
      - name: Run flake8
        run: flake8 .

      # execute Black on the root folder  
      - name: Run black
        run: black .
```

2. Test job

```yaml
test_code:
    name: Code testing
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout repository
        uses: actions/checkout@v3
        
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: 3.8
      
      - name: Install requirement txt
        run: pip install -r requirements.txt
  
      - name: Install Testing frameworks
        run: pip install pytest
        
      - name: Run Tests
        run: pytest test/test.py
```

3. Buikld and push job

```yaml
build_and_push:
    name: Containerize and Release
    runs-on: ubuntu-latest
    needs: [lint_code, test_code]
    #if: startsWith(github.event.ref, 'refs/tags/v')
    if: (github.event_name == 'release') && (github.repository == 'main')
    
    steps:
      - name: Checkout repository
        uses: actions/checkout@v3
        
      - name: Docker meta
        id: meta
        uses: docker/metadata-action@v4
        with:
          images: daniellettner/e-arts
      
      # Login to DockerHub account
      - name: Login to DockerHub
        uses: docker/login-action@v1 
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      
      # Build a Docker image based on provided Dockerfile
      - name: Build and push
        uses: docker/build-push-action@v2
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          
      - name: get release tag
        id: vars
        run: echo "tag=${GITHUB_REF#refs/*/}" >> $GITHUB_OUTPUT
        
      - name: Repository Dispatch - Staging
        # always update the staging environment
        uses: peter-evans/repository-dispatch@v1
        with:
          token: ${{ secrets.PAT }}
          repository: e-arts/e-arts-config-staging
          event-type: new-image
          client-payload: '{"image": "daniellettner/e-arts:${{ steps.vars.outputs.tag }}"}'
      
      - name: Repository Dispatch - Production
        if: github.event.release.prerelease == false
        uses: peter-evans/repository-dispatch@v1
        with:
          token: ${{ secrets.PAT }}
          repository: e-arts/e-arts-config-prod
          event-type: new-image
          client-payload: '{"image": "[user]/e-arts:${{ steps.vars.outputs.tag }}"}'
```

4. Full github workflow

```yaml
# This is a basic workflow to help you get started with Actions

name: CI

# Controls when the workflow will run
on:
  # Triggers the workflow (linting and testing) on push or pull request events for all branches
  push:
    branches:
        - "**"
 #   tags:
 #     - v*
  pull_request:
    branches:  
        - "**"
  release:
    types: [published]


  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

# A workflow run is made up of one or more jobs that can run sequentially or in parallel
jobs:
  lint_code:
    name: Code linting
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3
        
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: 3.8
      
      - name: Install requirement txt
        run: pip install -r requirements.txt
          
      - name: Install Linting frameworks
        run: pip install black flake8
      
      - name: Run flake8
        run: flake8 .
        
      - name: Run black
        run: black .
      
      #- name: Run linters
      #  uses: wearerequired/lint-action@v2
      #  with:
      #    black: true
      #    flake8: true
      #    continue_on_error: false
      
  test_code:
    name: Code testing
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout repository
        uses: actions/checkout@v3
        
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: 3.8
      
      - name: Install requirement txt
        run: pip install -r requirements.txt
  
      - name: Install Testing frameworks
        run: pip install pytest
        
      - name: Run Tests
        run: pytest test/test.py
    
  build_and_push:
    name: Containerize and Release
    runs-on: ubuntu-latest
    needs: [lint_code, test_code]
    #if: startsWith(github.event.ref, 'refs/tags/v')
    if: (github.event_name == 'release') && (github.repository == 'main')
    
    steps:
      - name: Checkout repository
        uses: actions/checkout@v3
        
      - name: Docker meta
        id: meta
        uses: docker/metadata-action@v4
        with:
          images: daniellettner/e-arts
      
      # Login to DockerHub account
      - name: Login to DockerHub
        uses: docker/login-action@v1 
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      
      # Build a Docker image based on provided Dockerfile
      - name: Build and push
        uses: docker/build-push-action@v2
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          
      - name: get release tag
        id: vars
        run: echo "tag=${GITHUB_REF#refs/*/}" >> $GITHUB_OUTPUT
        
      - name: Repository Dispatch - Staging
        # always update the staging environment
        uses: peter-evans/repository-dispatch@v1
        with:
          token: ${{ secrets.PAT }}
          repository: e-arts/e-arts-config-staging
          event-type: new-image
          client-payload: '{"image": "daniellettner/e-arts:${{ steps.vars.outputs.tag }}"}'
      
      - name: Repository Dispatch - Production
        if: github.event.release.prerelease == false
        uses: peter-evans/repository-dispatch@v1
        with:
          token: ${{ secrets.PAT }}
          repository: e-arts/e-arts-config-prod
          event-type: new-image
          client-payload: '{"image": "daniellettner/e-arts:${{ steps.vars.outputs.tag }}"}'
```



 


