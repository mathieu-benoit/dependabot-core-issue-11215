# Comment
FROM mcr.microsoft.com/dotnet/aspnet:10.0.2-noble@sha256:7feda9a96737a8c268cc7636c92d0efda3512ef019e3c409dd97c7c9ae9e2bdb AS setup

ARG TARGETARCH

COPY publish/$TARGETARCH /app/

RUN if [ "$TARGETARCH" = "amd64" ]; \
    then mv /app/datadog/linux-x64 /app/datadog/linux-amd64; rm -rf /app/datadog/linux-arm64; \
    elif [ "$TARGETARCH" = "arm64" ]; then rm -rf /app/datadog/linux-x64; \
    else echo "Unsupported TARGETARCH: $TARGETARCH"; exit 1; fi

# Comment
FROM mcr.microsoft.com/dotnet/aspnet:10.0.2-noble-chiseled@sha256:a80315337f5ca01b98f7fa8b13048cbf74f55cc8a996745ff16e40a7cea268f5

ARG BUILD_DATE
ARG COMMIT_SHA
ARG BUILD_URL
ARG TARGETARCH

COPY --from=setup /app /app

WORKDIR /app

ENTRYPOINT ["my", "executable"]