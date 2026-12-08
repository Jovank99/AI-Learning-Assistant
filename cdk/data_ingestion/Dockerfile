FROM public.ecr.aws/lambda/python:3.12
# OS security updates (Amazon Linux 2023).
# No compilers or -devel packages: every dependency installs from a prebuilt wheel,
# and gcc pulls in glibc-devel/kernel headers that fail the ECR image scan.
RUN dnf update -y && \
    dnf clean all
# Python dependencies (wheels only, so the build fails clearly if one ever needs compiling)
COPY requirements.txt ${LAMBDA_TASK_ROOT}
RUN pip install --upgrade pip && \
    pip install --no-cache-dir --only-binary=:all: -r requirements.txt
# Application code
COPY src/ ${LAMBDA_TASK_ROOT}
# Lambda entrypoint
CMD ["main.handler"]
