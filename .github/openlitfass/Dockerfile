# The openLitfass image this instance runs. Not built: the workflow
# .github/workflows/update-events.yml reads the image from the FROM line.
#
# Follows the core's main branch (tag "edge"), pinned by digest: every run
# uses exactly this image, even though the tag moves with each core push.
# Dependabot (.github/dependabot.yml) proposes the new digest as a pull
# request; for an urgent fix, update the digest by hand.
FROM ghcr.io/schreibtischhelden/openlitfass:edge@sha256:f7aa605781dacdfb13a4707173c6efa5220cdff15fa95b9a9c8e8020272d5917
