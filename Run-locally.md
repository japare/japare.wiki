How to run the program locally:


Required:

- docker
- go
- angular-cli


```
git clone https://github.com/japare/japare
cd japare
go build .
cd frontend
ng build --prod --base-href localhost:8000
cd ..
docker build --tag 'japare' .
docker run -p 8000:80000 japare
firefox localhost:8000
```