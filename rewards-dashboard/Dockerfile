FROM node:24-slim

WORKDIR /usr/src/rewards-dashboard

ENV NODE_ENV=production
# Everything persistent (point history, runs, activity, schedule) lives here.
# Mount a volume at /data or it's lost when the container is replaced.
ENV DATA_DIR=/data

# Version shown in the footer, in order of precedence:
#   1. the APP_VERSION build arg - the release workflow passes its Git tag;
#   2. a version already baked into public/version.js - the versioned Release
#      ZIP has its tag written there, and re-building it must not lose it;
#   3. package.json "version" - plain clones and `docker compose up -d --build`,
#      so local builds are versioned without any extra flag. The committed
#      "Development" marker (used by `node server.js`) does not count as baked in.
ARG APP_VERSION

COPY package.json ./
COPY server.js ./
COPY scripts ./scripts
COPY lib ./lib
COPY public ./public

RUN if [ -n "$APP_VERSION" ]; then \
      printf 'window.APP_VERSION = "%s";\n' "$APP_VERSION" > ./public/version.js; \
    elif grep -q 'Development' ./public/version.js; then \
      BAKED_VERSION="$(node -p "require('./package.json').version")" && \
      printf 'window.APP_VERSION = "%s";\n' "$BAKED_VERSION" > ./public/version.js; \
    fi

RUN mkdir -p /data

EXPOSE 8890

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD node -e "const u=process.env.DASHBOARD_USERNAME||'';const p=process.env.DASHBOARD_PASSWORD||'';const port=process.env.PORT||'8890';const headers=u&&p?{Authorization:'Basic '+Buffer.from(u+':'+p).toString('base64')}:{};fetch('http://127.0.0.1:'+port+'/api/health',{headers}).then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"

CMD ["node", "server.js"]
