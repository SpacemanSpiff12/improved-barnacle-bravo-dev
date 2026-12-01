# YGO Draw Odds

Deck Building app for Yu-Gi-Oh! calculating opening hand probabilities.

## ECHO Deployment

### Application Links
- **GitHub Repo:** [https://github.com/SpacemanSpiff12/improved-barnacle-bravo-dev](https://github.com/SpacemanSpiff12/improved-barnacle-bravo-dev)
- **GitHub Pages:** [https://spacemanspiff12.github.io/improved-barnacle-bravo-dev/](https://spacemanspiff12.github.io/improved-barnacle-bravo-dev/)
- **GCP Deployment:** [https://harwell.barrycumbie.com](https://harwell.barrycumbie.com)
- **GCP External IP:** `136.119.88.59`
- [SSH Verification Issue #1](https://github.com/SpacemanSpiff12/improved-barnacle-bravo-dev/issues/1)

### Deployment Summary
This application is deployed to a Google Cloud Compute Engine VM running Debian Linux and Nginx. The application is cloned from GitHub into `~/app` and its files are copied into `/var/www/html` for Nginx to serve.

### Linux Commands
- `git clone`: Clones the GitHub repository onto the VM.
- `sudo cp -a`: Copies application files to the Nginx document root.
- `curl -I`: Tests the web server's HTTP response headers.

## SSH Access Verification
I successfully connected to my GCP VM from my local computer using SSH key authentication. Both my public SSH key and the instructor's `student-key.pub` are authorized through GCP VM metadata.
- [SSH Verification Issue #1](https://github.com/SpacemanSpiff12/improved-barnacle-bravo-dev/issues/1)
