FROM amazonlinux:2023
ARG CACHEBUST=2026-12-16-06-51-12

COPY plbase-install.sh python-requirements.txt /

RUN /bin/bash /plbase-install.sh

CMD [ "/bin/bash" ]
