This is the code for [Andy Zeng](https://andyzeng.github.io/)'s academic website. Notably, this uses [Isotope](https://isotope.metafizzy.co/) to create subpages, so you can get fancy with "sort by category" features if you want to. You can customize the `data-filter` and `data-category` fields, as well as Isotope parameters in the JS code at the bottom of `index.html`. Feel free to download this for your own personal use. Remember to delete the analytics tags at the top of `index.html` that you do not want on your own website. I'd appreciate a link back to my website. Inspired by [Jon's website](https://jonbarron.info/).

## Research

The Research tab has two views. **First-Author Highlights** defaults to PerturBot (ICLR 2027) and StaMo (CVPR 2026). **Recent Papers** lists the three most recent accepted papers regardless of author position, ordered by conference date. Exclude preprint-only papers and technical reports. PerturBot appears in both views through one HTML entry.

Entries are static HTML in `index.html`. Use one `.publication-entry` per paper with a unique `id`, its research area class, `data-category="publication"`, `data-year`, `data-author-position`, and `data-lead-author`. Add `research-featured` for the two highlights and `research-recent` for the latest three. Keep recent entries in reverse chronological order and remove `research-recent` from the oldest entry when adding a new paper. Keep a featured entry even if it ages out of the recent list.

The December 17 catalog is preserved in commit `7ed400c`. The earlier list including preprints is preserved in `924b9e4`.

Each entry displays **Webpage · Code · PDF**. Preserve verified project/code URLs; when either is unavailable, point that label to the paper's PDF and mark the fallback in its tooltip and `data-link-fallback` attribute. PerturBot's title and thumbnail open its arXiv abstract; Webpage falls back to the public paper PDF, Code opens the repository, and PDF links directly to arXiv. Do not invent a URL or publish a private draft as a substitute. Use local thumbnails with intrinsic `width`, `height`, and descriptive `alt` text. Category counts are computed from entries; section and category selections are remembered separately when browser storage is available.

### December 17 additions

- **Phys-WorldBench** — Generative Models & World Models; ICLR 2027. Equal-contribution fourth author as confirmed by the author; full title and all fourteen authors checked against the OpenReview submission (`U8EfcFJzKX`) and [official project page](https://phys-worldbench.vercel.app/). `images/phys-worldbench.webp` is the project overview figure, proportionally resized.
- **Beyond the Happy Path (WorldReforge)** — Generative Models & World Models; arXiv preprint, 2026 ([arXiv:2611.33925](https://arxiv.org/abs/2611.33925)). Co-first author (2nd). Webpage, Code, and PDF use verified public destinations; `images/worldreforge.webp` is the arXiv teaser figure.
- **Just-in-Time Worlds (JiT-World)** — Generative Models & World Models; arXiv preprint, 2026 ([arXiv:2612.22951](https://arxiv.org/abs/2612.22951)). Seventh author (not lead author); placed ahead of StreamingSwap (also 7th, Oct 2026). `images/jit-world.webp` is Figure 1 from the official project page.
- **Sharing Corrections across Tasks** — Reinforcement Learning; arXiv preprint, 2026 ([arXiv:2611.38517](https://arxiv.org/abs/2611.38517)). Co-first author (3rd) as listed on the [official project page](https://huang2202.github.io/sharing-corrections/). No public code repository yet, so Code retains the documented PDF fallback; `images/sharing-corrections.webp` is the arXiv teaser figure.
- **RoboHarness-RL** — Reinforcement Learning; arXiv preprint, 2026 ([arXiv:2611.32016](https://arxiv.org/abs/2611.32016)). Co-first author (2nd). Webpage, Code, and PDF use verified public destinations; `images/roboharness-rl.webp` is the project teaser figure.

### October 27 additions

- **TTT-Sparse** — Foundation Model; EMNLP 2026. Title, all eight authors, equal-contribution marks for the first two authors, and venue were checked against [ACL Anthology](https://aclanthology.org/2026.emnlp-main.1575/) and its proceedings PDF. Mingyu Liu is the sixth author, not a lead author. No dedicated project page or official code repository was verified, so Webpage and Code retain the documented PDF fallback. The local `images/ttt-sparse.webp` thumbnail is Figure 1 from page 1 of the proceedings PDF.
- **StreamingSwap** — Generative Models & World Models; arXiv preprint, 2026. The full title and all eleven authors were checked against [arXiv:2610.26681](https://arxiv.org/abs/2610.26681) and the [official project](https://aim-uofa.github.io/StreamingSwap/). Mingyu Liu is the seventh author; only the first two authors are marked equal contributors. Webpage, Code and PDF use verified public destinations. `images/streamingswap.webp` is the complete [project method figure](https://aim-uofa.github.io/StreamingSwap/assets/method.png), proportionally resized without cropping.

These additions preserve existing papers, category order, and the News section.

Preview locally with `python3 -m http.server 8765 --bind 127.0.0.1`, then open `http://127.0.0.1:8765/` and select **Research**. No build step is required.

## Experience

The **Experience** tab lists education only: Zhejiang University (Sep. 2024–Present) and Huazhong University of Science and Technology (Sep. 2020–Jun. 2024). The dates come from the supplied CV, which is not included in the website.

Update the static entries in `#experience` when roles or dates change. Keep institution logos proportional and local; asset sources are recorded in `images/institutions/README.md`. The tab shares the existing navigation persistence without changing the Research filters or paper order.

## Profile

The portrait in the original right-hand profile slot uses `images/profile-portrait-hd.jpg`, a 1031-by-1031 center crop of the author's supplied illustration screenshot. On October 5, 2026, GPT Image 2 removed the screenshot's circular crop guide, dimmed outer overlay, and top gray strip using the author's supplied API. This is an AI-repaired image, not a recovered original. The display size and rounded corners remain unchanged. The earlier 200-by-200 LinkedIn thumbnail is retained as `images/linkedin-portrait.jpg`. Keep profile images local rather than relying on expiring LinkedIn image URLs. Experience lists Yuliang Liu and Xiang Bai as undergraduate advisors.
