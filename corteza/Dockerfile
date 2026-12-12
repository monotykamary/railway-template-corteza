FROM docker.io/cortezaproject/corteza:2026.9.1@sha256:5cb9e8c466e0ca4fe130d868e5b55c3a89e41fb13b2b6118a0b929d917b76102
COPY entrypoint.sh /usr/local/bin/corteza-railway-entrypoint
RUN chmod +x /usr/local/bin/corteza-railway-entrypoint
EXPOSE 80
ENTRYPOINT ["/usr/local/bin/corteza-railway-entrypoint"]
