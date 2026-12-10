# ============================================================
# .clusterfuzzlite/Dockerfile
# Base image for building the fuzz harnesses under ClusterFuzzLite.
# Dependabot keeps the pinned digest current.
# ============================================================

FROM gcr.io/oss-fuzz-base/base-builder@sha256:2d90b29754ce25b5bc2c2386a15dee582749f38983ecbab8c3f27b352a67e30e

COPY . $SRC/Shrtn
COPY .clusterfuzzlite/build.sh $SRC/

WORKDIR $SRC/Shrtn
