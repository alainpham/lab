---
name: create-lab-service
description: Add a Docker service to this lab repository from a user-provided image or project repository. Copy the model script, register the image in initlab, and expose the main HTTP endpoint through Traefik and the lowest available host port in 28000–28099.
---

# Create a lab service

Work from the lab root containing `initlab` and `model`.

1. Use the Docker image or project repository supplied by the user. For a repository, check its documentation and Dockerfile for the published image, internal HTTP port, readiness endpoint, and runtime requirements. If the project provides only a Dockerfile, determine the build context and a local image tag. Record the repository URL and build command alongside the image registration when a local build is needed.
2. Copy `model` to an executable script at the lab root named for the service. Use lowercase letters, digits, and underscores so the name can also form the shell variable `<service>_image`. Keep `runsvc`, `post_start_tasks`, and the exported user, group, and readiness settings expected by `lab run`. Replace the template command, environment, mounts, and readiness settings with the service's actual requirements. Place any required configuration files in `templates/<service>/config/`.
3. Keep the main HTTP endpoint on `${DOCKER_NETWORK_NAME}` with the template's Traefik HTTPS router for `<service>.${WILDCARD_DOMAIN}`. Set the Traefik load balancer's server port and scheme to match the service inside the container.
4. Run `list_ports` from `initlab` before assigning the host port. Use the first number of each `HOST:CONTAINER` mapping as the reservation and scan from 28000 through 28099 in ascending order. If you have access to the deployment host, also check whether the candidate can bind on `${EXPOSE_BINDADDRESS}`. Record when availability was checked against the repository only. If the range is full, report it. Publish the chosen port with a literal mapping such as `-p "${EXPOSE_BINDADDRESS}:28012:8080"`, substituting the selected host port and actual container port. The literal host port lets `list_ports` report the reservation for future services.
5. In the service image list in `initlab`, add `export <service>_image=<image-reference>` under the appropriate section. Include the supplied project URL as a comment when available. `lab run <service>` resolves the image through that export and loads the matching script by filename.
6. Run `bash -n` on both files and rerun `list_ports` to verify the new mapping and check for collisions. Report the image reference, Traefik hostname, and host binding.

To run the inventory without sourcing the rest of `initlab` or loading `secret`, use this from the lab root:

```bash
bash -c 'script_dir=$PWD; source <(sed -n "/^function list_ports()/,/^}/p" initlab); list_ports'
```
