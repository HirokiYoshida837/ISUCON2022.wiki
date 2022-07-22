
make

```Makefile


PROJECT_ROOT:=/home/isucon/isuumo/webapp
BUILD_DIR:=/home/isucon/isuumo/webapp/go
BIN_NAME:=isuumo


.PHONY: build
build:
	cd $(BUILD_DIR); \
	go build -o $(BIN_NAME)
	#TODO

.PHONY: deploy
deploy: build
	# restart services
	sudo systemctl start nginx
	sudo systemctl start mysql.service
	sudo systemctl start isuumo.go.service


.PHONY: gitpullmain
gitpullmain:
	git fetch --all
	git reset --hard origin/main
	git pull origin main


# make gitpull BRANCH=
.PHONY: gitpull
gitpullmain:
	git fetch --all
	git checkout ${BRANCH}


.PHONY: bench
bench:
	cd /home/isucon/isuumo/bench/
	./bench

```



```makefile
BUILD_DIR:=/home/isucon/webapp/go
BIN_NAME:=isucondition


.PHONY: build
build:
	cd $(BUILD_DIR); \
	go build -o $(BIN_NAME)

.PHONY: deploy
deploy: build
	sudo systemctl restart nginx; \
	sudo systemctl restart mysql.service; \
	sudo systemctl restart $(BIN_NAME).go.service


.PHONY: gitpullmain
gitpullmain:
	git fetch --all
	git checkout main
	git reset --hard
	git pull origin main


```