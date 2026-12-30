FROM ubuntu:resolute

ARG DEBIAN_FRONTEND=noninteractive

RUN if id -u 1000 >/dev/null 2>&1; then userdel -r "$(id -nu 1000)" || true; fi \
 && if getent group 1000 >/dev/null 2>&1; then groupdel "$(getent group 1000 | cut -d: -f1)" || true; fi

RUN useradd --create-home --shell /bin/bash --uid 1000 --user-group user \
 && apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl gettext-base git sudo systemd wget \
 && sudo -H -u user git clone --depth 1 https://github.com/alainpham/dotfiles /home/user/dotfiles \
 && cd /home/user/dotfiles \
 && osinstall/install agnc \
 && rm -rf /var/lib/apt/lists/*

RUN cat >> /home/user/.bashrc <<'BASHRC'
PS1='${debian_chroot:+($debian_chroot)}\[\033[01;33m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
BASHRC

USER 1000:1000

WORKDIR /home/user

# Pi is installed into the login user's NVM-managed Node.js environment.
ENTRYPOINT ["/usr/bin/tini", "--", "/bin/bash", "-lc", "source \"$HOME/.nvm/nvm.sh\" && exec pi \"$@\"", "pi"]
