FROM kong/httpbin:latest@sha256:49f52565ec05832913878bc1e93626c3d66b807f45704e100e57cd0661f32c03

# Add prefix middleware for subpath deployments (HTTPBIN_PREFIX env var)
# and custom /files endpoints
COPY prefix.py /httpbin/

CMD ["pipenv", "run", "gunicorn", "-b", "0.0.0.0:80", "prefix:app", "-k", "gevent"]
