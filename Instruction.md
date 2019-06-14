## Step 1
```
$git clone https://github.com/up1/demo-docker-k8s.git
$docker image build -t product .
$docker container run -d --rm -p 3000:3000 product
```