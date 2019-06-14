## Step 1
```
$git clone https://github.com/up1/demo-docker-k8s.git
$docker image build -t product .
$docker container run -d --rm -p 3000:3000 product
```

## Upload image to docker hub
```
$docker image tag product somkiat/product
$docker login
$docker image push somkiat/product
```