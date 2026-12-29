FROM debian:bookworm-slim

# このコンテナは「実行環境」専用。Claude Code・git・gh・エディタはホストで動かし、
# ビルド・テスト・dev サーバーだけをここで動かす(ホストからは dx コマンドで実行する。
# ~/.local/bin/dx)。ソース(このリポジトリ)はホストと同じ絶対パスに bind mount する(WORKSPACE。dev-container/.env で渡す)
#
# python3 は scripts/ の生成スクリプト(gen-sfx.py・gen-bgm.py・subset-font.py)用。
# python-is-python3 で `python` でも呼べるようにし、追加パッケージ(fonttools など)は
# 下で作る ~/.venv に入れる(システムの pip は PEP 668 で使えないため python3-pip は入れない)
# sox は scripts/gen-bgm.py が BGM を ogg vorbis に書き出すのに使う。
# build-essential / pkg-config は Rust のビルド(リンカ・build script)用。
# libx11-dev / libxi-dev / libgl1-mesa-dev / libasound2-dev は macroquad のネイティブビルドに必要。
# libxkbcommon0 / libxcursor1 は miniquad が実行時に dlopen する X11 まわりのライブラリ。
# libgl1-mesa-dri / libegl1 はホストの GPU(/dev/dri)で OpenGL を使う Mesa ドライバ、
# libasound2-plugins は ALSA の出力をホストの PulseAudio(pipewire-pulse)へ流すためのもの
# (どれも `cargo run` でネイティブのウィンドウをホストに出すため)
RUN apt-get update \
    && apt-get install -y --no-install-recommends git ca-certificates curl \
        python3 python3-venv python-is-python3 \
        sox \
        build-essential pkg-config \
        libx11-dev libxi-dev libgl1-mesa-dev libasound2-dev \
        libxkbcommon0 libxcursor1 libgl1-mesa-dri libegl1 libasound2-plugins \
    && rm -rf /var/lib/apt/lists/*

# Playwright(venv に pip install した Python 版)はコンテナ内で Chromium を起動するので、その実行に
# 要るシステムライブラリを入れる。入れるのは OS のパッケージの一覧だけで、版による違いはほとんど無いので
# 版は固定せず、一時的な venv の playwright で入れて捨てる(ブラウザ本体は ms-playwright volume に入れる)
RUN python3 -m venv /tmp/pw && /tmp/pw/bin/pip install --no-cache-dir -q playwright \
    && /tmp/pw/bin/playwright install-deps chromium \
    && rm -rf /tmp/pw /var/lib/apt/lists/*

# ALSA の default をホストの PulseAudio(PULSE_SERVER、compose で指定)に向ける
RUN printf 'pcm.!default { type pulse }\nctl.!default { type pulse }\n' > /etc/asound.conf

# ホストと同じ UID/GID 1000 で dev-container ユーザーを明示的に作成する
# (bind mount したソースをホストと同じ権限で読み書きするため)
RUN groupadd -g 1000 dev-container \
    && useradd -m -u 1000 -g dev-container -s /bin/bash dev-container

# ソースはホストと同じ絶対パスに bind mount する。エラーやスタックトレースに出るパスが
# ホストと一致し、ホストの Claude Code やエディタがそのまま開けるようにするため。
# マウントポイントを dev-container 所有で作っておく
ARG WORKSPACE
RUN mkdir -p ${WORKSPACE} && chown dev-container:dev-container ${WORKSPACE}
WORKDIR ${WORKSPACE}

# named volume にするディレクトリ。volume の初回作成時にイメージ側の所有権がコピーされるよう、
# 先に dev-container 所有で作っておく
# - ~/.config: コンテナ内のツールのログイン状態や設定
# - ~/.cache/pip: 全 dev コンテナで共有するキャッシュ
# - ~/.cargo/registry, ~/.cargo/git: crates と git 依存(roommate-sdk)のキャッシュ
# - ~/.cache/ms-playwright: Playwright の Chromium(版は venv の playwright で決まる。compose.yml 参照)
RUN mkdir -p /home/dev-container/.config /home/dev-container/.cache/pip \
        /home/dev-container/.cache/ms-playwright \
        /home/dev-container/.cargo/registry /home/dev-container/.cargo/git \
    && chown -R dev-container:dev-container /home/dev-container/.config \
        /home/dev-container/.cache /home/dev-container/.cargo

USER dev-container

# Python の venv はイメージで作り、コンテナごとの named volume(venv)で永続化する
# (全コンテナで共有すると依存が混ざり、Python のバージョン違いで壊れるため)。
# venv は Python のマイナーバージョンに依存するので、FROM の Debian リリース
# (bookworm = Python 3.11)を変えたら venv volume を作り直す
ENV VIRTUAL_ENV=/home/dev-container/.venv
RUN python3 -m venv $VIRTUAL_ENV
ENV PATH=$VIRTUAL_ENV/bin:$PATH

# Rust は rustup で dev-container ユーザーのホーム(~/.cargo, ~/.rustup)に入れる。
# root 所有にすると rustup update / cargo install が書き込めないため。
# wasm32-unknown-unknown は公開用の WASM ビルド。ツールチェーンは CI と同じく stable
ENV PATH=/home/dev-container/.cargo/bin:$PATH
RUN curl -fsSL https://sh.rustup.rs | sh -s -- -y --no-modify-path --profile minimal \
        --component rustfmt,clippy --target wasm32-unknown-unknown
