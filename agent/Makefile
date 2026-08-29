REPO_HACK_DIR := $(abspath $(dir $(lastword $(MAKEFILE_LIST)))../hack)
include $(REPO_HACK_DIR)/tools.mk

.DEFAULT_GOAL := build

.PHONY: build test tidy lint fmt image

# agent is built unstripped (-N -l) so it can always be attached to with
# Delve, in-cluster or locally (dlv exec ./bin/agent).
build:
	GOOS=linux GOARCH=amd64 go build -gcflags="all=-N -l" -o bin/agent ./cmd/agent
	GOOS=linux GOARCH=amd64 go build -o bin/nsrestore ./cmd/nsrestore

# Agent image: unstripped binary, runs under headless Delve on :2345.
# Requires the api and compliance build contexts, same as the `agent` target.
image:
	docker build --platform linux/amd64 --target agent \
		--build-context api=../api --build-context compliance=../hack/compliance \
		-t snapshot-agent:latest .

test:
	go test ./...

fmt:
	gofmt -w .

tidy:
	go mod tidy

lint: $(GOLANGCI_LINT)
	$(GOLANGCI_LINT) run --timeout=5m ./...
