# Complete DevOps Cheat Sheet 2025

## Table of Contents
1. [Git & Version Control](#git--version-control)
2. [Docker & Containerization](#docker--containerization)
3. [Docker Compose](#docker-compose)
4. [Kubernetes (kubectl)](#kubernetes-kubectl)
5. [Terraform & Infrastructure as Code](#terraform--infrastructure-as-code)
6. [AWS CLI](#aws-cli)
7. [Jenkins & CI/CD](#jenkins--cicd)
8. [Ansible & Configuration Management](#ansible--configuration-management)
9. [Linux & System Commands](#linux--system-commands)
10. [Monitoring & Logging](#monitoring--logging)

---

## Git & Version Control

### Basic Git Commands

#### 1. **git init**
- **Purpose**: Initialize a new Git repository
- **Where Used**: Start of any new project
- **Syntax**: `git init [project-name]`
- **Example**: `git init my-app` → Creates a new Git repository in `my-app` folder

#### 2. **git clone [url]**
- **Purpose**: Clone an existing repository
- **Where Used**: Getting a copy of a remote repository locally
- **Syntax**: `git clone [repository-url]`
- **Example**: `git clone https://github.com/user/myproject.git` → Clones the repository to local machine

#### 3. **git status**
- **Purpose**: Check the status of your working directory
- **Where Used**: Before committing, to see which files are modified
- **Syntax**: `git status`
- **Example**: `git status` → Shows untracked files, modified files, staged changes

#### 4. **git add [file]**
- **Purpose**: Stage files for commit
- **Where Used**: Preparing changes to be committed
- **Syntax**: `git add [filename]` or `git add .` (all files)
- **Example**: 
  ```bash
  git add index.js      # Stage specific file
  git add .             # Stage all modified files
  ```

#### 5. **git commit -m "[message]"**
- **Purpose**: Record changes to the repository
- **Where Used**: After staging, to create a checkpoint in history
- **Syntax**: `git commit -m "[descriptive message]"`
- **Example**: `git commit -m "Fix: resolve login bug in auth module"` → Creates a commit with message

#### 6. **git push [alias] [branch]**
- **Purpose**: Upload local commits to remote repository
- **Where Used**: After committing, to sync changes to central repository
- **Syntax**: `git push [remote-name] [branch-name]`
- **Example**: 
  ```bash
  git push origin main    # Push to main branch
  git push origin feature # Push to feature branch
  ```

#### 7. **git pull**
- **Purpose**: Fetch and merge changes from remote repository
- **Where Used**: Getting latest changes from team before working
- **Syntax**: `git pull [remote] [branch]`
- **Example**: `git pull origin main` → Fetches and merges latest changes from main branch

#### 8. **git branch**
- **Purpose**: List, create, or delete branches
- **Where Used**: Managing different development branches
- **Syntax**: `git branch [branch-name]`
- **Example**:
  ```bash
  git branch              # List all local branches
  git branch dev-feature  # Create new branch
  git branch -d old-feature # Delete branch
  ```

#### 9. **git checkout [branch]**
- **Purpose**: Switch between branches
- **Where Used**: Moving between different feature branches or main branch
- **Syntax**: `git checkout [branch-name]`
- **Example**: `git checkout develop` → Switches to develop branch

#### 10. **git checkout -b [branch]**
- **Purpose**: Create and switch to a new branch in one command
- **Where Used**: Starting work on new feature
- **Syntax**: `git checkout -b [new-branch-name]`
- **Example**: `git checkout -b feature/user-auth` → Creates and switches to new branch

#### 11. **git merge [branch]**
- **Purpose**: Merge one branch into current branch
- **Where Used**: Combining feature branch with main branch
- **Syntax**: `git merge [branch-name]`
- **Example**: `git merge feature/payment` → Merges payment feature into current branch

#### 12. **git remote -v**
- **Purpose**: List remote repositories with URLs
- **Where Used**: Managing connections to remote repositories
- **Syntax**: `git remote -v`
- **Example**: `git remote -v` → Shows origin, upstream, and other remote URLs

#### 13. **git log**
- **Purpose**: Display commit history
- **Where Used**: Reviewing what changes were made and when
- **Syntax**: `git log [--oneline] [--graph]`
- **Example**:
  ```bash
  git log --oneline          # One line per commit
  git log --graph --all      # Visual tree of commits
  ```

#### 14. **git rebase [branch]**
- **Purpose**: Reapply commits on top of another branch
- **Where Used**: Keeping commit history clean before merging
- **Syntax**: `git rebase [branch-name]`
- **Example**: `git rebase main` → Replays current branch commits on top of main

#### 15. **git stash**
- **Purpose**: Temporarily store modified tracked files
- **Where Used**: When you need to switch branches but aren't ready to commit
- **Syntax**: `git stash [push -m "message"]`
- **Example**:
  ```bash
  git stash                    # Save current changes
  git stash pop                # Restore last stashed changes
  git stash list               # List all stashes
  ```

#### 16. **git cherry-pick [commit]**
- **Purpose**: Pick specific commit and apply to current branch
- **Where Used**: Applying specific fixes from another branch
- **Syntax**: `git cherry-pick [commit-hash]`
- **Example**: `git cherry-pick abc123def` → Applies commit abc123def to current branch

#### 17. **git fetch --prune**
- **Purpose**: Fetch from remote and remove deleted remote branches locally
- **Where Used**: Cleaning up local branch references
- **Syntax**: `git fetch --prune [remote]`
- **Example**: `git fetch --prune origin` → Removes local refs for deleted remote branches

#### 18. **git clean -df**
- **Purpose**: Remove untracked files and directories
- **Where Used**: Cleaning working directory
- **Syntax**: `git clean -df`
- **Example**: `git clean -df` → Force removes untracked files and folders

#### 19. **git push --tags**
- **Purpose**: Push all tags to remote repository
- **Where Used**: Publishing version releases
- **Syntax**: `git push --tags`
- **Example**: `git push --tags` → Uploads all tags to remote

#### 20. **git tag [tag-name]**
- **Purpose**: Create a version tag
- **Where Used**: Marking release versions or important milestones
- **Syntax**: `git tag [version]`
- **Example**: `git tag v1.0.0` → Creates a tag for version 1.0.0

---

## Docker & Containerization

### Image Management

#### 1. **docker build**
- **Purpose**: Build an image from a Dockerfile
- **Where Used**: Creating custom Docker images
- **Syntax**: `docker build -t [image-name]:[tag] [path-to-dockerfile]`
- **Example**:
  ```bash
  docker build -t myapp:1.0 .
  docker build -t myapp:latest -f ./Dockerfile .
  ```
- **Common Flags**:
  - `-t`: Tag the image
  - `-f`: Specify Dockerfile location
  - `--build-arg`: Pass build variables

#### 2. **docker pull [image]**
- **Purpose**: Download an image from Docker registry
- **Where Used**: Getting base images or pre-built images
- **Syntax**: `docker pull [registry]/[image]:[tag]`
- **Example**:
  ```bash
  docker pull nginx                          # From Docker Hub
  docker pull nginx:1.23                     # Specific version
  docker pull gcr.io/project/app:latest      # From Google Container Registry
  ```

#### 3. **docker push [image]**
- **Purpose**: Upload image to a registry
- **Where Used**: Publishing images to Docker Hub or private registry
- **Syntax**: `docker push [registry]/[image]:[tag]`
- **Example**:
  ```bash
  docker push myregistry.azurecr.io/myapp:1.0
  docker push docker.io/username/myapp:latest
  ```

#### 4. **docker images**
- **Purpose**: List all images on the system
- **Where Used**: Checking available images and their sizes
- **Syntax**: `docker images [options]`
- **Example**:
  ```bash
  docker images                              # List all images
  docker images --no-trunc                   # Show full image IDs
  docker images --filter "dangling=true"     # Show unused images
  ```

#### 5. **docker rmi [image]**
- **Purpose**: Remove one or more images
- **Where Used**: Cleaning up unused images to save disk space
- **Syntax**: `docker rmi [image-id|image-name]`
- **Example**:
  ```bash
  docker rmi myapp:1.0
  docker rmi -f myapp:latest              # Force remove
  docker rmi $(docker images -q)          # Remove all images
  ```

#### 6. **docker tag [source] [target]**
- **Purpose**: Create a new tag that references an image
- **Where Used**: Creating different versions or registry URLs for same image
- **Syntax**: `docker tag [source-image] [target-image]`
- **Example**: `docker tag myapp:latest myregistry.azurecr.io/myapp:v1.0`

#### 7. **docker inspect [image|container]**
- **Purpose**: Return detailed information about Docker object
- **Where Used**: Debugging, checking configuration, viewing layers
- **Syntax**: `docker inspect [image-id|container-id]`
- **Example**:
  ```bash
  docker inspect nginx:latest
  docker inspect --format='{{.Config.Env}}' myapp
  ```

#### 8. **docker history [image]**
- **Purpose**: Show history and layers of an image
- **Where Used**: Understanding image composition and size
- **Syntax**: `docker history [image-name]`
- **Example**: `docker history myapp:latest` → Shows each layer and its size

#### 9. **docker save [image] -o [file]**
- **Purpose**: Save image to tar archive
- **Where Used**: Transferring images without registry
- **Syntax**: `docker save [image-name] -o [filename.tar]`
- **Example**: `docker save myapp:latest -o myapp.tar`

#### 10. **docker load -i [file]**
- **Purpose**: Load image from tar archive
- **Where Used**: Restoring saved images
- **Syntax**: `docker load -i [filename.tar]`
- **Example**: `docker load -i myapp.tar`

### Container Management

#### 1. **docker run**
- **Purpose**: Create and start a new container
- **Where Used**: Launching applications in containers
- **Syntax**: `docker run [options] [image] [command]`
- **Example**:
  ```bash
  docker run -d -p 8080:80 --name webserver nginx
  docker run -it ubuntu bash                    # Interactive terminal
  docker run -e "ENV=prod" myapp                # With environment variable
  docker run -v /host/path:/container/path app  # With volume mount
  ```
- **Common Flags**:
  - `-d`: Detached mode (background)
  - `-it`: Interactive terminal
  - `-p`: Port mapping
  - `-e`: Environment variables
  - `-v`: Volume mounting
  - `--name`: Container name
  - `--restart`: Restart policy
  - `--rm`: Auto remove on exit

#### 2. **docker ps**
- **Purpose**: List containers
- **Where Used**: Checking running containers
- **Syntax**: `docker ps [options]`
- **Example**:
  ```bash
  docker ps                    # Running containers only
  docker ps -a                 # All containers (running + stopped)
  docker ps -l                 # Last created container
  ```

#### 3. **docker stop [container]**
- **Purpose**: Stop running container(s)
- **Where Used**: Gracefully shutting down containers
- **Syntax**: `docker stop [container-id|container-name]`
- **Example**:
  ```bash
  docker stop myapp
  docker stop $(docker ps -q)  # Stop all running containers
  ```

#### 4. **docker start [container]**
- **Purpose**: Start stopped container(s)
- **Where Used**: Restarting previously stopped containers
- **Syntax**: `docker start [container-id|container-name]`
- **Example**: `docker start myapp`

#### 5. **docker restart [container]**
- **Purpose**: Restart container(s)
- **Where Used**: Reloading application configuration
- **Syntax**: `docker restart [container-id|container-name]`
- **Example**: `docker restart webserver`

#### 6. **docker kill [container]**
- **Purpose**: Kill running container(s)
- **Where Used**: Force stopping unresponsive containers
- **Syntax**: `docker kill [container-id|container-name]`
- **Example**: `docker kill -s SIGTERM myapp`

#### 7. **docker rm [container]**
- **Purpose**: Remove container(s)
- **Where Used**: Cleaning up unused containers
- **Syntax**: `docker rm [container-id|container-name]`
- **Example**:
  ```bash
  docker rm myapp
  docker rm -f myapp               # Force remove running container
  docker rm $(docker ps -aq)       # Remove all containers
  ```

#### 8. **docker exec [container] [command]**
- **Purpose**: Execute command in running container
- **Where Used**: Running commands, debugging, accessing shell
- **Syntax**: `docker exec [options] [container-id|container-name] [command]`
- **Example**:
  ```bash
  docker exec -it myapp bash           # Interactive shell
  docker exec myapp ps aux             # Check processes
  docker exec myapp npm test           # Run tests
  ```

#### 9. **docker logs [container]**
- **Purpose**: Fetch logs from container
- **Where Used**: Debugging, monitoring application output
- **Syntax**: `docker logs [options] [container-id|container-name]`
- **Example**:
  ```bash
  docker logs myapp
  docker logs -f myapp                 # Follow logs (tail -f)
  docker logs --tail 100 myapp         # Last 100 lines
  docker logs --since 2025-01-01 myapp # Since specific date
  ```

#### 10. **docker attach [container]**
- **Purpose**: Connect to running container
- **Where Used**: Viewing real-time output of container
- **Syntax**: `docker attach [container-id|container-name]`
- **Example**: `docker attach myapp`

#### 11. **docker cp [source] [dest]**
- **Purpose**: Copy files between host and container
- **Where Used**: Transferring files, debugging
- **Syntax**: `docker cp [container]:[path] [host-path]` or reverse
- **Example**:
  ```bash
  docker cp myapp:/app/logs/error.log ./error.log
  docker cp ./config.yaml myapp:/etc/config.yaml
  ```

#### 12. **docker stats [container]**
- **Purpose**: Display live resource usage statistics
- **Where Used**: Monitoring container performance
- **Syntax**: `docker stats [options] [container-id|container-name]`
- **Example**:
  ```bash
  docker stats myapp                # Real-time stats for one container
  docker stats                      # Stats for all containers
  ```

#### 13. **docker commit [container] [image]**
- **Purpose**: Create new image from container changes
- **Where Used**: Saving container state as image (not recommended, use Dockerfile)
- **Syntax**: `docker commit [container-id|container-name] [image-name]`
- **Example**: `docker commit myapp-instance myapp:custom`

#### 14. **docker port [container]**
- **Purpose**: List port mappings for container
- **Where Used**: Checking exposed ports
- **Syntax**: `docker port [container-id|container-name]`
- **Example**: `docker port webserver`

#### 15. **docker rename [old-name] [new-name]**
- **Purpose**: Rename a container
- **Where Used**: Organization and management
- **Syntax**: `docker rename [old-name] [new-name]`
- **Example**: `docker rename old_app new_app`

### Network & Volume Management

#### 1. **docker network create**
- **Purpose**: Create a custom network
- **Where Used**: Enabling container-to-container communication
- **Syntax**: `docker network create [options] [network-name]`
- **Example**:
  ```bash
  docker network create myapp-net
  docker network create -d bridge mybridge
  docker network create -d overlay myoverlay     # For Docker Swarm
  ```

#### 2. **docker network connect**
- **Purpose**: Connect container to network
- **Where Used**: Adding container to existing network
- **Syntax**: `docker network connect [network-name] [container-id|container-name]`
- **Example**: `docker network connect myapp-net myapp`

#### 3. **docker network ls**
- **Purpose**: List all networks
- **Where Used**: Viewing available networks
- **Syntax**: `docker network ls`
- **Example**: `docker network ls`

#### 4. **docker volume create**
- **Purpose**: Create a named volume
- **Where Used**: Persistent storage for containers
- **Syntax**: `docker volume create [volume-name]`
- **Example**: `docker volume create myapp-data`

#### 5. **docker volume ls**
- **Purpose**: List all volumes
- **Where Used**: Checking persistent storage
- **Syntax**: `docker volume ls`
- **Example**: `docker volume ls`

#### 6. **docker volume rm**
- **Purpose**: Remove volume(s)
- **Where Used**: Cleaning up unused storage
- **Syntax**: `docker volume rm [volume-name]`
- **Example**: `docker volume rm myapp-data`

### Debugging & Maintenance

#### 1. **docker info**
- **Purpose**: Display system-wide information
- **Where Used**: Checking Docker configuration and status
- **Syntax**: `docker info`
- **Example**: `docker info`

#### 2. **docker version**
- **Purpose**: Show Docker version information
- **Where Used**: Verifying Docker installation
- **Syntax**: `docker version`
- **Example**: `docker version`

#### 3. **docker system prune**
- **Purpose**: Remove unused data (containers, images, networks, volumes)
- **Where Used**: Cleaning up Docker system
- **Syntax**: `docker system prune [options]`
- **Example**:
  ```bash
  docker system prune           # Remove unused resources
  docker system prune -a        # Include dangling images
  docker system prune --volumes # Include unused volumes
  ```

#### 4. **docker diff [container]**
- **Purpose**: Show changes to files in container
- **Where Used**: Debugging, understanding modifications
- **Syntax**: `docker diff [container-id|container-name]`
- **Example**: `docker diff myapp`

---

## Docker Compose

### Configuration & Lifecycle

#### 1. **docker compose up**
- **Purpose**: Build, create, and start services
- **Where Used**: Starting entire application stack
- **Syntax**: `docker compose up [options] [service]`
- **Example**:
  ```bash
  docker compose up                 # Start all services
  docker compose up -d              # Detached mode (background)
  docker compose up --build         # Rebuild images
  docker compose up --scale db=2    # Scale service
  ```

#### 2. **docker compose down**
- **Purpose**: Stop and remove containers, networks
- **Where Used**: Shutting down entire stack
- **Syntax**: `docker compose down [options]`
- **Example**:
  ```bash
  docker compose down
  docker compose down -v            # Also remove volumes
  docker compose down --rmi all     # Remove all images
  ```

#### 3. **docker compose ps**
- **Purpose**: List services in compose stack
- **Where Used**: Checking status of services
- **Syntax**: `docker compose ps [options]`
- **Example**: `docker compose ps`

#### 4. **docker compose logs**
- **Purpose**: View logs from services
- **Where Used**: Debugging service issues
- **Syntax**: `docker compose logs [options] [service]`
- **Example**:
  ```bash
  docker compose logs
  docker compose logs -f            # Follow logs
  docker compose logs web           # Specific service
  docker compose logs --tail 50 db  # Last 50 lines
  ```

#### 5. **docker compose exec**
- **Purpose**: Execute command in running service
- **Where Used**: Running commands in services
- **Syntax**: `docker compose exec [service] [command]`
- **Example**:
  ```bash
  docker compose exec web bash
  docker compose exec db mysql -u root -p
  ```

#### 6. **docker compose stop**
- **Purpose**: Stop running services
- **Where Used**: Pausing services without removing
- **Syntax**: `docker compose stop [service]`
- **Example**:
  ```bash
  docker compose stop          # All services
  docker compose stop web      # Specific service
  ```

#### 7. **docker compose start**
- **Purpose**: Start stopped services
- **Where Used**: Resuming paused services
- **Syntax**: `docker compose start [service]`
- **Example**: `docker compose start`

#### 8. **docker compose restart**
- **Purpose**: Restart services
- **Where Used**: Reloading configurations
- **Syntax**: `docker compose restart [service]`
- **Example**: `docker compose restart`

#### 9. **docker compose pull**
- **Purpose**: Pull latest images for services
- **Where Used**: Updating images without rebuilding
- **Syntax**: `docker compose pull`
- **Example**: `docker compose pull`

#### 10. **docker compose build**
- **Purpose**: Build images for services
- **Where Used**: Creating custom images from Dockerfile
- **Syntax**: `docker compose build [options] [service]`
- **Example**:
  ```bash
  docker compose build
  docker compose build --no-cache web    # Without cache
  ```

### Docker Compose YAML Configuration

#### Basic Structure:
```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "8000:5000"
    environment:
      - DEBUG=true
    volumes:
      - .:/code
    depends_on:
      - db
    networks:
      - mynet

  db:
    image: postgres:13
    environment:
      - POSTGRES_DB=mydb
      - POSTGRES_PASSWORD=password
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - mynet

volumes:
  db_data:

networks:
  mynet:
    driver: bridge
```

#### Key Sections:
- **services**: Define containers (web, db, cache, etc.)
- **volumes**: Define persistent storage
- **networks**: Define networking configuration
- **environment**: Set environment variables
- **ports**: Map container ports to host
- **depends_on**: Define service dependencies
- **build**: Build from Dockerfile

---

## Kubernetes (kubectl)

### Cluster & Context Management

#### 1. **kubectl cluster-info**
- **Purpose**: Display cluster endpoint information
- **Where Used**: Verifying cluster connectivity
- **Syntax**: `kubectl cluster-info [dump]`
- **Example**: `kubectl cluster-info`

#### 2. **kubectl config set-context**
- **Purpose**: Set current context
- **Where Used**: Switching between clusters
- **Syntax**: `kubectl config set-context [context-name]`
- **Example**: `kubectl config set-context my-cluster`

#### 3. **kubectl config current-context**
- **Purpose**: Display current context
- **Where Used**: Verifying active cluster
- **Syntax**: `kubectl config current-context`
- **Example**: `kubectl config current-context`

#### 4. **kubectl version**
- **Purpose**: Display Kubernetes version
- **Where Used**: Checking version compatibility
- **Syntax**: `kubectl version [--client] [--short]`
- **Example**: `kubectl version --short`

### Resource Management (Deployment/Service)

#### 1. **kubectl apply -f**
- **Purpose**: Apply configuration from file
- **Where Used**: Creating/updating resources from YAML
- **Syntax**: `kubectl apply -f [file|directory]`
- **Example**:
  ```bash
  kubectl apply -f deployment.yaml
  kubectl apply -f ./manifests/        # Apply all YAML files in directory
  ```

#### 2. **kubectl create -f**
- **Purpose**: Create resources from file
- **Where Used**: Creating new resources
- **Syntax**: `kubectl create -f [file|directory]`
- **Example**: `kubectl create -f service.yaml`

#### 3. **kubectl delete**
- **Purpose**: Delete resources
- **Where Used**: Removing deployments, pods, services
- **Syntax**: `kubectl delete [resource-type] [resource-name]`
- **Example**:
  ```bash
  kubectl delete deployment myapp
  kubectl delete pod my-pod
  kubectl delete -f deployment.yaml
  ```

#### 4. **kubectl get**
- **Purpose**: List resources
- **Where Used**: Viewing deployments, pods, services
- **Syntax**: `kubectl get [resource-type] [options]`
- **Example**:
  ```bash
  kubectl get pods
  kubectl get deployments
  kubectl get services
  kubectl get nodes
  kubectl get all                    # All resources
  kubectl get pods -n kube-system   # Specific namespace
  kubectl get pods -o wide          # Detailed view
  kubectl get pods --watch          # Watch changes
  ```

#### 5. **kubectl describe**
- **Purpose**: Show detailed resource information
- **Where Used**: Debugging resources
- **Syntax**: `kubectl describe [resource-type] [resource-name]`
- **Example**:
  ```bash
  kubectl describe pod my-pod
  kubectl describe deployment myapp
  kubectl describe node node-1
  ```

#### 6. **kubectl logs**
- **Purpose**: View container logs
- **Where Used**: Debugging application issues
- **Syntax**: `kubectl logs [pod-name] [options]`
- **Example**:
  ```bash
  kubectl logs my-pod
  kubectl logs my-pod -c container-name    # Specific container
  kubectl logs -f my-pod                   # Follow logs
  kubectl logs my-pod --tail=100           # Last 100 lines
  ```

#### 7. **kubectl exec**
- **Purpose**: Execute command in pod
- **Where Used**: Running commands, accessing shell
- **Syntax**: `kubectl exec [pod-name] [options] -- [command]`
- **Example**:
  ```bash
  kubectl exec -it my-pod -- /bin/bash
  kubectl exec my-pod -- ps aux
  ```

#### 8. **kubectl port-forward**
- **Purpose**: Forward port to pod
- **Where Used**: Accessing services locally
- **Syntax**: `kubectl port-forward [pod|service] [local-port]:[pod-port]`
- **Example**:
  ```bash
  kubectl port-forward my-pod 8080:8080
  kubectl port-forward svc/myservice 8080:80
  ```

### Scaling & Rollout Management

#### 1. **kubectl scale**
- **Purpose**: Scale deployment replicas
- **Where Used**: Handling load changes
- **Syntax**: `kubectl scale [resource] [resource-name] --replicas=[count]`
- **Example**: `kubectl scale deployment myapp --replicas=5`

#### 2. **kubectl rollout status**
- **Purpose**: Check rollout status
- **Where Used**: Verifying deployment progress
- **Syntax**: `kubectl rollout status [resource-type]/[resource-name]`
- **Example**: `kubectl rollout status deployment/myapp`

#### 3. **kubectl rollout history**
- **Purpose**: View rollout history
- **Where Used**: Tracking deployment versions
- **Syntax**: `kubectl rollout history [resource-type]/[resource-name]`
- **Example**: `kubectl rollout history deployment/myapp`

#### 4. **kubectl rollout undo**
- **Purpose**: Rollback to previous version
- **Where Used**: Reverting failed deployments
- **Syntax**: `kubectl rollout undo [resource-type]/[resource-name]`
- **Example**: `kubectl rollout undo deployment/myapp`

#### 5. **kubectl set image**
- **Purpose**: Update image for deployment
- **Where Used**: Rolling updates with new image
- **Syntax**: `kubectl set image [resource]/[name] [container]=[image]`
- **Example**: `kubectl set image deployment/myapp myapp=myapp:2.0`

### Node Management

#### 1. **kubectl get nodes**
- **Purpose**: List all nodes in cluster
- **Where Used**: Monitoring cluster nodes
- **Syntax**: `kubectl get nodes [options]`
- **Example**: `kubectl get nodes -o wide`

#### 2. **kubectl describe node**
- **Purpose**: Show node details
- **Where Used**: Debugging node issues
- **Syntax**: `kubectl describe node [node-name]`
- **Example**: `kubectl describe node node-1`

#### 3. **kubectl cordon**
- **Purpose**: Mark node as unschedulable
- **Where Used**: Preparing node for maintenance
- **Syntax**: `kubectl cordon [node-name]`
- **Example**: `kubectl cordon node-1`

#### 4. **kubectl drain**
- **Purpose**: Evict pods from node
- **Where Used**: Safely removing node from service
- **Syntax**: `kubectl drain [node-name] [options]`
- **Example**: `kubectl drain node-1 --ignore-daemonsets`

#### 5. **kubectl uncordon**
- **Purpose**: Mark node as schedulable
- **Where Used**: Returning node to service
- **Syntax**: `kubectl uncordon [node-name]`
- **Example**: `kubectl uncordon node-1`

### Namespace Management

#### 1. **kubectl create namespace**
- **Purpose**: Create namespace
- **Where Used**: Logical resource segregation
- **Syntax**: `kubectl create namespace [namespace-name]`
- **Example**: `kubectl create namespace production`

#### 2. **kubectl get namespaces**
- **Purpose**: List namespaces
- **Where Used**: Viewing available namespaces
- **Syntax**: `kubectl get namespaces`
- **Example**: `kubectl get namespaces`

#### 3. **kubectl delete namespace**
- **Purpose**: Delete namespace
- **Where Used**: Cleaning up isolated environments
- **Syntax**: `kubectl delete namespace [namespace-name]`
- **Example**: `kubectl delete namespace dev`

---

## Terraform & Infrastructure as Code

### Initialization & Planning

#### 1. **terraform init**
- **Purpose**: Initialize Terraform working directory
- **Where Used**: Starting new Terraform project or after cloning
- **Syntax**: `terraform init [options]`
- **Example**:
  ```bash
  terraform init
  terraform init -upgrade          # Upgrade providers
  terraform init -backend=false    # Skip backend initialization
  ```

#### 2. **terraform validate**
- **Purpose**: Validate Terraform configuration syntax
- **Where Used**: Checking for syntax errors
- **Syntax**: `terraform validate`
- **Example**: `terraform validate`

#### 3. **terraform plan**
- **Purpose**: Generate execution plan
- **Where Used**: Preview changes before applying
- **Syntax**: `terraform plan [options]`
- **Example**:
  ```bash
  terraform plan
  terraform plan -out=tfplan       # Save plan to file
  terraform plan -var="env=prod"   # Override variables
  terraform plan -target="aws_instance.web" # Plan specific resource
  ```

#### 4. **terraform apply**
- **Purpose**: Apply infrastructure changes
- **Where Used**: Creating/modifying infrastructure
- **Syntax**: `terraform apply [plan-file]`
- **Example**:
  ```bash
  terraform apply                  # Prompts for confirmation
  terraform apply -auto-approve    # Skip confirmation
  terraform apply tfplan           # Apply saved plan
  ```

### State Management

#### 1. **terraform state list**
- **Purpose**: List resources in state
- **Where Used**: Viewing managed resources
- **Syntax**: `terraform state list`
- **Example**: `terraform state list`

#### 2. **terraform state show**
- **Purpose**: Show state resource details
- **Where Used**: Inspecting specific resource state
- **Syntax**: `terraform state show [resource-name]`
- **Example**: `terraform state show aws_instance.web`

#### 3. **terraform state rm**
- **Purpose**: Remove resource from state
- **Where Used**: Unmanaging resources
- **Syntax**: `terraform state rm [resource-name]`
- **Example**: `terraform state rm aws_instance.old`

#### 4. **terraform state mv**
- **Purpose**: Move resource in state
- **Where Used**: Reorganizing state structure
- **Syntax**: `terraform state mv [source] [destination]`
- **Example**: `terraform state mv aws_instance.old aws_instance.new`

#### 5. **terraform state pull**
- **Purpose**: Download remote state to local file
- **Where Used**: Backing up state
- **Syntax**: `terraform state pull > state.tfstate`
- **Example**: `terraform state pull > backup.tfstate`

#### 6. **terraform state push**
- **Purpose**: Update remote state from local
- **Where Used**: Restoring state
- **Syntax**: `terraform state push [file]`
- **Example**: `terraform state push backup.tfstate`

#### 7. **terraform show**
- **Purpose**: Show state or plan details
- **Where Used**: Viewing current state
- **Syntax**: `terraform show`
- **Example**: `terraform show`

### Workspace & Cleanup

#### 1. **terraform workspace new**
- **Purpose**: Create new workspace
- **Where Used**: Separate environments (dev, prod)
- **Syntax**: `terraform workspace new [workspace-name]`
- **Example**: `terraform workspace new prod`

#### 2. **terraform workspace select**
- **Purpose**: Switch to workspace
- **Where Used**: Changing environments
- **Syntax**: `terraform workspace select [workspace-name]`
- **Example**: `terraform workspace select prod`

#### 3. **terraform workspace list**
- **Purpose**: List workspaces
- **Where Used**: Viewing available environments
- **Syntax**: `terraform workspace list`
- **Example**: `terraform workspace list`

#### 4. **terraform destroy**
- **Purpose**: Destroy infrastructure
- **Where Used**: Removing all managed resources
- **Syntax**: `terraform destroy [options]`
- **Example**:
  ```bash
  terraform destroy
  terraform destroy -auto-approve
  terraform destroy -target="aws_instance.web"
  ```

#### 5. **terraform refresh**
- **Purpose**: Reconcile state with reality
- **Where Used**: Updating state after manual changes
- **Syntax**: `terraform refresh`
- **Example**: `terraform refresh`

### Import & Advanced

#### 1. **terraform import**
- **Purpose**: Import existing infrastructure
- **Where Used**: Adding existing resources to state
- **Syntax**: `terraform import [resource-type].[name] [id]`
- **Example**: `terraform import aws_instance.existing i-1234567890abcdef0`

#### 2. **terraform providers**
- **Purpose**: List required providers
- **Where Used**: Checking provider dependencies
- **Syntax**: `terraform providers`
- **Example**: `terraform providers`

#### 3. **terraform output**
- **Purpose**: Display output values
- **Where Used**: Getting infrastructure details
- **Syntax**: `terraform output [output-name]`
- **Example**: `terraform output instance_ip`

---

## AWS CLI

### Configuration & Authentication

#### 1. **aws configure**
- **Purpose**: Configure AWS credentials and region
- **Where Used**: Initial AWS CLI setup
- **Syntax**: `aws configure [--profile profile-name]`
- **Example**:
  ```bash
  aws configure                # Default profile
  aws configure --profile prod # Specific profile
  ```

#### 2. **aws sts get-caller-identity**
- **Purpose**: Verify AWS credentials
- **Where Used**: Testing authentication
- **Syntax**: `aws sts get-caller-identity`
- **Example**: `aws sts get-caller-identity`

### EC2 Commands

#### 1. **aws ec2 describe-instances**
- **Purpose**: List EC2 instances
- **Where Used**: Viewing infrastructure
- **Syntax**: `aws ec2 describe-instances [--instance-ids id]`
- **Example**:
  ```bash
  aws ec2 describe-instances
  aws ec2 describe-instances --instance-ids i-1234567890abcdef0
  ```

#### 2. **aws ec2 run-instances**
- **Purpose**: Launch EC2 instance
- **Where Used**: Creating new servers
- **Syntax**: `aws ec2 run-instances --image-id ami-xxx [options]`
- **Example**:
  ```bash
  aws ec2 run-instances --image-id ami-12345678 --instance-type t2.micro --count 1
  ```

#### 3. **aws ec2 start-instances**
- **Purpose**: Start stopped instance
- **Where Used**: Restarting servers
- **Syntax**: `aws ec2 start-instances --instance-ids [id]`
- **Example**: `aws ec2 start-instances --instance-ids i-1234567890abcdef0`

#### 4. **aws ec2 stop-instances**
- **Purpose**: Stop running instance
- **Where Used**: Stopping servers temporarily
- **Syntax**: `aws ec2 stop-instances --instance-ids [id]`
- **Example**: `aws ec2 stop-instances --instance-ids i-1234567890abcdef0`

#### 5. **aws ec2 terminate-instances**
- **Purpose**: Terminate instance
- **Where Used**: Deleting servers permanently
- **Syntax**: `aws ec2 terminate-instances --instance-ids [id]`
- **Example**: `aws ec2 terminate-instances --instance-ids i-1234567890abcdef0`

### S3 Commands

#### 1. **aws s3 ls**
- **Purpose**: List S3 buckets or objects
- **Where Used**: Browsing S3 storage
- **Syntax**: `aws s3 ls [s3://bucket-name]`
- **Example**:
  ```bash
  aws s3 ls                           # List buckets
  aws s3 ls s3://my-bucket            # List objects
  aws s3 ls s3://my-bucket/prefix/    # List with prefix
  ```

#### 2. **aws s3 cp**
- **Purpose**: Copy files to/from S3
- **Where Used**: Uploading/downloading files
- **Syntax**: `aws s3 cp [source] [destination]`
- **Example**:
  ```bash
  aws s3 cp file.txt s3://my-bucket/
  aws s3 cp s3://my-bucket/file.txt ./
  aws s3 cp folder/ s3://my-bucket/ --recursive
  ```

#### 3. **aws s3 sync**
- **Purpose**: Synchronize directories with S3
- **Where Used**: Backup and continuous sync
- **Syntax**: `aws s3 sync [source] [destination]`
- **Example**:
  ```bash
  aws s3 sync . s3://my-bucket/
  aws s3 sync s3://my-bucket/ ./local-copy
  ```

#### 4. **aws s3 rm**
- **Purpose**: Delete objects from S3
- **Where Used**: Removing files
- **Syntax**: `aws s3 rm [s3-path]`
- **Example**:
  ```bash
  aws s3 rm s3://my-bucket/file.txt
  aws s3 rm s3://my-bucket/ --recursive  # Delete all
  ```

### Lambda Commands

#### 1. **aws lambda list-functions**
- **Purpose**: List Lambda functions
- **Where Used**: Viewing deployed functions
- **Syntax**: `aws lambda list-functions`
- **Example**: `aws lambda list-functions`

#### 2. **aws lambda create-function**
- **Purpose**: Create Lambda function
- **Where Used**: Deploying new functions
- **Syntax**: `aws lambda create-function --function-name [name] [options]`
- **Example**:
  ```bash
  aws lambda create-function \
    --function-name my-function \
    --runtime python3.9 \
    --role arn:aws:iam::123456789:role/lambda-role \
    --handler index.handler \
    --zip-file fileb://function.zip
  ```

#### 3. **aws lambda update-function-code**
- **Purpose**: Update Lambda function code
- **Where Used**: Deploying updates
- **Syntax**: `aws lambda update-function-code --function-name [name] [options]`
- **Example**:
  ```bash
  aws lambda update-function-code \
    --function-name my-function \
    --zip-file fileb://new-function.zip
  ```

#### 4. **aws lambda invoke**
- **Purpose**: Invoke Lambda function
- **Where Used**: Testing functions
- **Syntax**: `aws lambda invoke --function-name [name] [output-file]`
- **Example**: `aws lambda invoke --function-name my-function output.json`

---

## Jenkins & CI/CD

### Pipeline Basics

#### Pipeline Declarative Syntax:
```groovy
pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
                sh 'npm install'
                sh 'npm run build'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Testing...'
                sh 'npm test'
            }
        }
        
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                echo 'Deploying...'
                sh './deploy.sh'
            }
        }
    }
    
    post {
        always {
            echo 'Pipeline completed'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}
```

### Key Jenkins Concepts

#### 1. **Pipeline Stages**
- **Purpose**: Logical divisions of CI/CD workflow
- **Where Used**: Organizing build, test, deploy
- **Example**: Build → Test → Deploy stages

#### 2. **Pipeline Steps**
- **Purpose**: Individual commands/tasks
- **Where Used**: Running shell commands, scripts
- **Example**: `sh 'npm test'`, `echo 'Hello'`

#### 3. **Agents**
- **Purpose**: Define where pipeline runs
- **Where Used**: Multiple build machines
- **Syntax**: `agent any`, `agent { label 'docker' }`

#### 4. **Post Actions**
- **Purpose**: Actions after pipeline completes
- **Where Used**: Cleanup, notifications
- **Example**: `post { always { ... } }`

#### 5. **Triggers**
- **Purpose**: What starts the pipeline
- **Where Used**: Automatic builds on code push
- **Example**: Poll SCM, webhook triggers

#### 6. **Environment Variables**
- **Purpose**: Configure pipeline behavior
- **Where Used**: Passing secrets, settings
- **Syntax**: `environment { VAR = 'value' }`

---

## Ansible & Configuration Management

### Basic Playbook Structure

#### Simple Playbook:
```yaml
---
- name: Configure web servers
  hosts: webservers
  become: yes
  
  vars:
    package_name: nginx
    service_name: nginx
  
  tasks:
    - name: Install packages
      apt:
        name: "{{ package_name }}"
        state: present
    
    - name: Start service
      service:
        name: "{{ service_name }}"
        state: started
        enabled: yes
  
  handlers:
    - name: Restart nginx
      service:
        name: "{{ service_name }}"
        state: restarted
```

### Ansible Commands

#### 1. **ansible-playbook**
- **Purpose**: Execute Ansible playbook
- **Where Used**: Configuration management
- **Syntax**: `ansible-playbook [playbook-file] [options]`
- **Example**:
  ```bash
  ansible-playbook site.yml
  ansible-playbook site.yml --extra-vars "env=prod"
  ansible-playbook site.yml -i inventory.ini
  ```

#### 2. **ansible-inventory**
- **Purpose**: Inspect inventory
- **Where Used**: Checking hosts
- **Syntax**: `ansible-inventory --list -i [inventory]`
- **Example**: `ansible-inventory --list -i hosts.ini`

#### 3. **ansible-vault**
- **Purpose**: Encrypt/decrypt sensitive files
- **Where Used**: Securing credentials
- **Syntax**: `ansible-vault [create|edit|view] [file]`
- **Example**:
  ```bash
  ansible-vault create secrets.yml
  ansible-vault view secrets.yml
  ansible-vault edit secrets.yml
  ```

### Ansible Modules

#### 1. **apt / yum**
- **Purpose**: Install packages
- **Example**:
  ```yaml
  - name: Install nginx
    apt:
      name: nginx
      state: present
  ```

#### 2. **service**
- **Purpose**: Manage services
- **Example**:
  ```yaml
  - name: Start nginx
    service:
      name: nginx
      state: started
      enabled: yes
  ```

#### 3. **user**
- **Purpose**: Manage users
- **Example**:
  ```yaml
  - name: Create user
    user:
      name: appuser
      state: present
      shell: /bin/bash
  ```

#### 4. **copy**
- **Purpose**: Copy files
- **Example**:
  ```yaml
  - name: Copy config
    copy:
      src: nginx.conf
      dest: /etc/nginx/nginx.conf
  ```

#### 5. **template**
- **Purpose**: Template with Jinja2
- **Example**:
  ```yaml
  - name: Configure app
    template:
      src: app.conf.j2
      dest: /etc/app/config
  ```

---

## Linux & System Commands

### File & Directory Operations

#### 1. **ls**
- **Purpose**: List files and directories
- **Syntax**: `ls [options] [path]`
- **Example**:
  ```bash
  ls -la                  # Long format with hidden files
  ls -lh                  # Human-readable sizes
  ls -lt                  # Sort by modification time
  ```

#### 2. **cd**
- **Purpose**: Change directory
- **Syntax**: `cd [directory]`
- **Example**:
  ```bash
  cd /home/user
  cd ..                   # Parent directory
  cd ~                    # Home directory
  ```

#### 3. **pwd**
- **Purpose**: Print working directory
- **Syntax**: `pwd`
- **Example**: `pwd`

#### 4. **mkdir**
- **Purpose**: Create directory
- **Syntax**: `mkdir [options] [directory]`
- **Example**:
  ```bash
  mkdir mydir
  mkdir -p path/to/dir   # Create nested dirs
  ```

#### 5. **rm**
- **Purpose**: Remove files/directories
- **Syntax**: `rm [options] [file|directory]`
- **Example**:
  ```bash
  rm file.txt
  rm -r directory/       # Recursive
  rm -f file             # Force remove
  ```

#### 6. **cp**
- **Purpose**: Copy files
- **Syntax**: `cp [source] [destination]`
- **Example**:
  ```bash
  cp file.txt file_backup.txt
  cp -r source/ dest/    # Copy directory
  ```

#### 7. **mv**
- **Purpose**: Move/rename files
- **Syntax**: `mv [source] [destination]`
- **Example**:
  ```bash
  mv old_name.txt new_name.txt
  mv file.txt /new/path/
  ```

#### 8. **touch**
- **Purpose**: Create empty file or update timestamp
- **Syntax**: `touch [filename]`
- **Example**: `touch newfile.txt`

#### 9. **cat**
- **Purpose**: View file contents
- **Syntax**: `cat [file]`
- **Example**: `cat config.yaml`

#### 10. **grep**
- **Purpose**: Search for patterns in files
- **Syntax**: `grep [options] [pattern] [file]`
- **Example**:
  ```bash
  grep "error" logfile.log
  grep -r "pattern" directory/    # Recursive search
  grep -i "case-insensitive"      # Ignore case
  ```

#### 11. **find**
- **Purpose**: Search for files
- **Syntax**: `find [path] [options]`
- **Example**:
  ```bash
  find . -name "*.log"
  find /home -type d -name "node_modules"
  find . -mtime -7                # Modified in last 7 days
  ```

#### 12. **tar**
- **Purpose**: Archive/compress files
- **Syntax**: `tar [options] [file.tar] [source]`
- **Example**:
  ```bash
  tar -czf archive.tar.gz folder/     # Create gzipped archive
  tar -xzf archive.tar.gz             # Extract
  tar -tf archive.tar.gz              # List contents
  ```

#### 13. **zip**
- **Purpose**: Compress files
- **Syntax**: `zip [options] [archive.zip] [files]`
- **Example**:
  ```bash
  zip -r archive.zip folder/
  unzip archive.zip
  ```

### System Information & Monitoring

#### 1. **ps**
- **Purpose**: List running processes
- **Syntax**: `ps [options]`
- **Example**:
  ```bash
  ps aux                  # All processes with details
  ps aux | grep node      # Find specific process
  ```

#### 2. **top**
- **Purpose**: Real-time system monitoring
- **Syntax**: `top [options]`
- **Example**: `top` or `top -u username`

#### 3. **htop**
- **Purpose**: Enhanced system monitoring
- **Syntax**: `htop`
- **Example**: `htop`

#### 4. **free**
- **Purpose**: Display memory usage
- **Syntax**: `free [options]`
- **Example**:
  ```bash
  free -h                 # Human-readable format
  free -m                 # In megabytes
  ```

#### 5. **df**
- **Purpose**: Disk space usage
- **Syntax**: `df [options]`
- **Example**:
  ```bash
  df -h                   # Human-readable format
  df -i                   # Inode usage
  ```

#### 6. **du**
- **Purpose**: Directory size
- **Syntax**: `du [options] [directory]`
- **Example**:
  ```bash
  du -sh                  # Total directory size
  du -sh *                # Size of each item
  ```

#### 7. **systemctl**
- **Purpose**: Manage services
- **Syntax**: `systemctl [command] [service]`
- **Example**:
  ```bash
  systemctl start nginx           # Start service
  systemctl stop nginx            # Stop service
  systemctl restart nginx         # Restart service
  systemctl enable nginx          # Enable on boot
  systemctl status nginx          # Check status
  systemctl is-enabled nginx      # Check if enabled
  ```

#### 8. **journalctl**
- **Purpose**: View system logs
- **Syntax**: `journalctl [options]`
- **Example**:
  ```bash
  journalctl -u nginx             # Logs for service
  journalctl -f                   # Follow logs
  journalctl --since "2024-01-01" # Since date
  ```

### User & Permission Management

#### 1. **sudo**
- **Purpose**: Execute with superuser privileges
- **Syntax**: `sudo [command]`
- **Example**: `sudo apt-get update`

#### 2. **chmod**
- **Purpose**: Change file permissions
- **Syntax**: `chmod [permissions] [file]`
- **Example**:
  ```bash
  chmod 755 script.sh              # rwxr-xr-x
  chmod +x script.sh               # Add execute permission
  chmod -R 644 directory/          # Recursive
  ```

#### 3. **chown**
- **Purpose**: Change file owner
- **Syntax**: `chown [owner]:[group] [file]`
- **Example**: `chown user:group file.txt`

#### 4. **whoami**
- **Purpose**: Current logged-in user
- **Syntax**: `whoami`
- **Example**: `whoami`

#### 5. **id**
- **Purpose**: User and group information
- **Syntax**: `id [username]`
- **Example**: `id`

### Network Commands

#### 1. **ifconfig / ip**
- **Purpose**: Display network configuration
- **Syntax**: `ifconfig` or `ip addr show`
- **Example**: `ip addr show`

#### 2. **ping**
- **Purpose**: Test network connectivity
- **Syntax**: `ping [host]`
- **Example**: `ping google.com`

#### 3. **netstat / ss**
- **Purpose**: Network statistics
- **Syntax**: `netstat [options]` or `ss [options]`
- **Example**:
  ```bash
  netstat -tuln               # Listening ports
  ss -tuln                    # Same with ss
  ```

#### 4. **curl**
- **Purpose**: Download/test URLs
- **Syntax**: `curl [options] [url]`
- **Example**:
  ```bash
  curl http://example.com
  curl -X POST -d "data" http://api.example.com
  curl -H "Authorization: Bearer token" http://api.example.com
  ```

#### 5. **wget**
- **Purpose**: Download files
- **Syntax**: `wget [url]`
- **Example**: `wget http://example.com/file.zip`

#### 6. **ssh**
- **Purpose**: Secure shell connection
- **Syntax**: `ssh [user@host]`
- **Example**:
  ```bash
  ssh user@192.168.1.10
  ssh -i key.pem user@host       # With key file
  ```

#### 7. **scp**
- **Purpose**: Secure copy over SSH
- **Syntax**: `scp [source] [destination]`
- **Example**:
  ```bash
  scp file.txt user@host:/remote/path
  scp user@host:/remote/file ./
  ```

### Process Management

#### 1. **kill**
- **Purpose**: Terminate process
- **Syntax**: `kill [signal] [PID]`
- **Example**:
  ```bash
  kill 1234
  kill -9 1234              # Force kill
  ```

#### 2. **killall**
- **Purpose**: Kill by process name
- **Syntax**: `killall [process-name]`
- **Example**: `killall node`

#### 3. **pidof**
- **Purpose**: Get process ID by name
- **Syntax**: `pidof [process-name]`
- **Example**: `pidof node`

#### 4. **jobs**
- **Purpose**: List background jobs
- **Syntax**: `jobs`
- **Example**: `jobs`

#### 5. **fg / bg**
- **Purpose**: Bring to foreground / background
- **Syntax**: `fg [job] / bg [job]`
- **Example**: `fg %1`

### File Content & Editing

#### 1. **nano**
- **Purpose**: Simple text editor
- **Syntax**: `nano [filename]`
- **Example**: `nano config.yaml`
- **Keys**: Ctrl+O (save), Ctrl+X (exit)

#### 2. **vim / vi**
- **Purpose**: Advanced text editor
- **Syntax**: `vim [filename]`
- **Example**: `vim config.yaml`
- **Keys**: i (insert), Esc (normal), :w (save), :q (quit)

#### 3. **head**
- **Purpose**: Show first lines of file
- **Syntax**: `head -n [number] [file]`
- **Example**: `head -20 logfile.log`

#### 4. **tail**
- **Purpose**: Show last lines of file
- **Syntax**: `tail -n [number] [file]`
- **Example**:
  ```bash
  tail -100 logfile.log
  tail -f logfile.log        # Follow log
  ```

#### 5. **wc**
- **Purpose**: Count lines/words/characters
- **Syntax**: `wc [options] [file]`
- **Example**:
  ```bash
  wc -l file.txt             # Count lines
  wc -w file.txt             # Count words
  ```

#### 6. **diff**
- **Purpose**: Compare files
- **Syntax**: `diff [file1] [file2]`
- **Example**: `diff config.old config.new`

#### 7. **sed**
- **Purpose**: Stream editor for text processing
- **Syntax**: `sed [options] [command] [file]`
- **Example**:
  ```bash
  sed 's/old/new/' file.txt       # Replace first occurrence
  sed 's/old/new/g' file.txt      # Replace all
  sed -i 's/old/new/g' file.txt   # In-place edit
  ```

#### 8. **awk**
- **Purpose**: Text processing and data extraction
- **Syntax**: `awk [pattern] [action] [file]`
- **Example**:
  ```bash
  awk '{print $1}' file.txt       # Print first field
  awk -F: '{print $1}' /etc/passwd # Custom field separator
  ```

### Shell Scripting Basics

#### Basic Script Structure:
```bash
#!/bin/bash

# Variables
NAME="DevOps"
COUNT=5

# Arrays
SERVERS=("server1" "server2" "server3")

# String interpolation
echo "Hello, $NAME!"

# Conditionals
if [ $COUNT -gt 3 ]; then
    echo "Count is greater than 3"
elif [ $COUNT -eq 3 ]; then
    echo "Count equals 3"
else
    echo "Count is less than 3"
fi

# Loops
for i in {1..5}; do
    echo "Number: $i"
done

# For loop with array
for server in "${SERVERS[@]}"; do
    echo "Processing $server"
done

# While loop
while [ $COUNT -gt 0 ]; do
    echo "Countdown: $COUNT"
    COUNT=$((COUNT - 1))
done

# Functions
deploy_app() {
    echo "Deploying application..."
    return 0
}

# Function call
deploy_app
```

#### Important Commands:

#### 1. **chmod +x**
- **Purpose**: Make script executable
- **Syntax**: `chmod +x script.sh`
- **Example**: `chmod +x deploy.sh`

#### 2. **Cron Jobs**
- **Purpose**: Schedule periodic tasks
- **Syntax**: `crontab -e` (edit), `crontab -l` (list)
- **Example**: `0 2 * * * /path/to/backup.sh` (Daily at 2 AM)

---

## Monitoring & Logging

### Prometheus Commands

#### 1. **Query Metrics**
- **Purpose**: Query Prometheus for metrics
- **Syntax**: HTTP GET `http://prometheus:9090/api/v1/query?query=[metric]`
- **Example**: `curl "http://localhost:9090/api/v1/query?query=up"`

#### 2. **Common Metrics**
- `up`: Scrape success (1=up, 0=down)
- `node_cpu_seconds_total`: CPU time
- `node_memory_MemAvailable_bytes`: Available memory
- `container_memory_usage_bytes`: Docker memory
- `http_requests_total`: Request count

### ELK Stack Commands

#### 1. **Elasticsearch**
- **Purpose**: Store and search logs
- **Health Check**: `curl -X GET "localhost:9200/_cluster/health?pretty"`
- **Index Management**: `curl -X GET "localhost:9200/_cat/indices?v"`

#### 2. **Logstash**
- **Purpose**: Parse and transform logs
- **Configuration**: Define in `/etc/logstash/conf.d/`

#### 3. **Kibana**
- **Purpose**: Visualize logs
- **Web Interface**: Access at `http://localhost:5601`

### Docker Monitoring

#### 1. **docker stats**
- **Purpose**: Real-time container stats
- **Syntax**: `docker stats [container]`
- **Example**: `docker stats myapp`

#### 2. **docker events**
- **Purpose**: Real-time events
- **Syntax**: `docker events`
- **Example**: `docker events --filter type=container`

---

## Best Practices Summary

### Version Control
- Commit small, meaningful changes frequently
- Use descriptive commit messages
- Review code before merging
- Maintain separate branches for features

### Docker
- Use specific image tags (avoid `latest`)
- Multi-stage builds for production
- Minimize layer count
- Scan images for vulnerabilities

### Kubernetes
- Use namespaces for resource segregation
- Define resource requests and limits
- Use health checks (liveness, readiness probes)
- Implement network policies

### Terraform
- Use remote state backend
- Store sensitive data in Vault
- Review plans before applying
- Use modules for reusability

### CI/CD
- Automate all tests
- Keep builds fast (< 10 minutes ideal)
- Implement security scanning
- Monitor pipeline metrics

### Linux/Shell
- Use proper error handling (`set -e`)
- Quote variables (`"$var"`)
- Use functions for reusable code
- Log all important operations

---

This comprehensive cheat sheet covers the essential DevOps tools and commands with detailed explanations, usage contexts, and practical examples for each command. Use this as a quick reference guide for your daily DevOps work!