# Start with slim Python 3.13 image
FROM python:3.13.10-slim

# Copy uv binary from official uv image (multi-stage build pattern)
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

# Set working directory 
# x RUN python /app/pipeline.py -> RUN python pipeline.py
WORKDIR /app

# Add virtual environment to PATH so we can use installed packages
ENV PATH="/app/.venv/bin:$PATH"

# Copy dependency files first (better layer caching)
COPY "pyproject.toml" "uv.lock" ".python-version" ./

# Create a Python virtual environment in /app/.venv
# and install all dependencies from uv.lock
# This ensures builds are reproducible and isolated
RUN uv sync --locked

# Copy application code
COPY pipeline.py pipeline.py

# Set entry point
# uv run python pipeline.py
ENTRYPOINT ["uv", "run", "python", "pipeline.py"]

# docker build -t test:pandas .
# docker run -it --rm test:pandas 12