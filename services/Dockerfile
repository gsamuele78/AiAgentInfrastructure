# ============================================================
#  Immagine LiteLLM + callback di compressione Headroom.
#
#  ATTENZIONE all'installer: l'immagine upstream e' Wolfi con un venv
#  creato da `uv sync` in /app/.venv (PATH="/app/.venv/bin:$PATH").
#  NON contiene pip -- ne' il binario ne' il modulo -- ne' uv a runtime.
#  Per questo `RUN pip install ...` falliva con "pip: not found" e la CI
#  non e' mai passata: si porta uv da un'immagine dedicata e si installa
#  esplicitamente DENTRO il venv, che e' l'unico python che il proxy usa.
# ============================================================
# FROM letterali, tag + digest (debito #1, ADR-0020): Dependabot (docker) li legge
# e propone gli aggiornamenti; un ARG nel FROM non lo vedrebbe. Il digest e'
# l'indice multi-arch: lo stesso tag non puo' cambiare contenuto sotto i piedi.
# v1.104.2 e' cio' a cui puntava `main-stable` il 2026-10-10: il pin congela lo
# stato di oggi, il cooldown di 14 giorni vale per gli aggiornamenti successivi.
# uv: stessa versione che usa il Dockerfile upstream di LiteLLM.
FROM ghcr.io/astral-sh/uv:0.14.0@sha256:63f073253f2826c7776cfd6072c08003422c4ada0ed87c7edc734ad2358f2c7f AS uvbin

# SICUREZZA (2026-12-23): gli advisory LiteLLM del 18/12 (GHSA-6g5v-v6mm-qqfv 9.9,
# GHSA-pr9m-xfj5-j534 9.8 senza autenticazione, + altri tre) colpiscono tutto
# sotto 1.108.33. Le release corrette piu' alte (1.112.9, 1.113.7, 1.114.1) non
# sono su ghcr.io: si usa la LTS 1.108.34. Eccezione al cooldown di 14 giorni.
# dependabot.yml ignora i rami ancora vulnerabili. Mai
# general_settings.parse_request_body_like_route: false (riapre il 6g5v).
FROM ghcr.io/berriai/litellm-database:v1.108.34@sha256:1babf845a5c6e16f6b969615b0eb713cdc2fb97cf3c52442f78af1094441f6e5

# Extra di headroom-ai. Default: vuoto = solo il core.
# Il callback importa litellm, httpx e moduli interni di headroom: il core basta.
# NON usare "[all]" alla leggera: su linux/x86_64 gli extra 'ml' e 'voice'
# tirano dentro torch + transformers (~3 GB) in una VM da 20 GB con 2 GB di
# limite RAM. Se serve un extra, dichiaralo esplicitamente (es. "[relevance]").
ARG HEADROOM_EXTRAS=""

COPY --from=uvbin /uv /usr/local/bin/uv
# La versione viene da requirements-callback.txt (vincolo, -c): gli extra restano
# scelti da HEADROOM_EXTRAS, ma headroom-ai non puo' salire da solo.
COPY requirements-callback.txt /tmp/requirements-callback.txt
RUN uv pip install --no-cache --python /app/.venv/bin/python \
      -c /tmp/requirements-callback.txt "headroom-ai${HEADROOM_EXTRAS}"

# Gate fail-fast: se il callback non importa, la build fallisce QUI, non in produzione.
RUN /app/.venv/bin/python -c "from headroom.integrations.litellm_callback import HeadroomCallback; print('HeadroomCallback OK')"
