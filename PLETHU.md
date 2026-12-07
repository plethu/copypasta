# plethu patch to Copypasta

This fork's `main` carries one change that plethu's native apps need, on top of Copypasta's
upstream `master` at `c429615b` (past 0.10.2): a Wayland clipboard constructor that takes ownership
of the display, keeps it alive across both clipboard handles, and stops the worker before releasing
it. The original raw constructor is still available.

[plethu/xilem](https://github.com/plethu/xilem)'s `main` builds its clipboard this way, so
[Recite](https://github.com/plethu/recite)'s Writer, [cuebook](https://github.com/plethu/cuebook)'s
lab, [dapple](https://github.com/plethu/dapple)'s lab and [segno](https://github.com/plethu/segno)
pin a revision of this `main`.

Tests cover constructor errors, rejection of a borrowed owner, and the native display's lifetime;
the native tests need a Wayland compositor the test owns. Drop this when equivalent upstream
behaviour is available and verified.

Alacritty's contribution policy excludes LLM-generated content. This change was written with LLM
assistance, so it isn't proposed upstream in this form.
