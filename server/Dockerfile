FROM alpine:latest

# download and unzip PocketBase
WORKDIR /pb
COPY ./pocketbase .
RUN chmod +x /pb/pocketbase

# uncomment to copy the local pb_hooks dir into the image
# COPY ./pb_hooks /pb/pb_hooks

EXPOSE 8080
CMD ["/pb/pocketbase", "serve", "--http=0.0.0.0:8080"]
