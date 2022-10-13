Use this guide when an instructor requests that a grading image for their course be updated

# Procedure for the Instructor

1. Clone the Tango repository
2. locate your Dockerfile in the vmms directory and make any necessary updates
3. Build and test a container using your updated Dockerfile
4. Create a PR with your changes

# Build the Docker container

1. Review and merge PR with the Dockerfile for the new image
2. Log in to any x86 box that can build Docker containers
3. clone/pull the Tango repo
4. Build the Docker image from your updated file
```
docker build -t ubautograding/{image_name} - < {dockerfile_name}
```
5. Push the new image to DockerHub
```
docker login
docker push ubautograding/{image_name}:{tag}
```

# Deploy the New Image to All Nodes

1. Login to Armstrong as autograder
```
sudo su autograder
```
2. Switch to scripts directory
```
cd ~/Scripts/parallel_ssh
```
3. Run Dave's magic script, sit back, and enjoy!
```
./pull_image.sh ubautograding/{image_name}
```