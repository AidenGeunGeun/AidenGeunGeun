<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.webp">
  <img src="assets/banner-light.webp" alt="Aiden Kim" width="100%">
</picture>

### I like making the same model run faster on the same hardware.

Right now that's [Vein](https://github.com/AidenGeunGeun/Vein), a Mac app that turns a 55-minute class into text in about 10 seconds on an M4 Pro. Nothing leaves the Mac.

Before that, Heejun Lee and I made offline GRPO on a 119B model 15.9× faster on the same eight GPUs. It took 1st place in the Mistral Optimization track of the [Halo Competition](https://aidengeungeun.github.io/?cv#halo), with 1,011 teams from 63 countries taking part overall.

[My paper](https://arxiv.org/abs/2610.37386) is about how little of a Mixture-of-Experts model each token needs. Reading 17.8% of the routed-expert weights keeps 98.1% of the accuracy, and choosing which ones takes no calibration data. The [code](https://github.com/AidenGeunGeun/calibration-free-moe) runs in vLLM.

I also build tools for the agents I work with. With [opencode-context-compress](https://github.com/AidenGeunGeun/opencode-context-compress), an agent whose session gets too long writes its own handoff and keeps going. [kaist-mail](https://github.com/AidenGeunGeun/kaist-mail) exists because my friends skipped school email over the login.

I study aerospace engineering at KAIST, do research at [MLAI Lab](https://www.mlai-kaist.com/), and I'm co-founder and CTO of [Pathtent](https://pathtent.ai).

[Website](https://aidengeungeun.github.io) · [CV](https://aidengeungeun.github.io/?cv) · [LinkedIn](https://www.linkedin.com/in/geunhyoung-aiden-kim-6788553a2/) · [X](https://x.com/VibeCodeAiden) · [Email](mailto:skybluejacket@kaist.ac.kr)
