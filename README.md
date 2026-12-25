### Hi, I'm Sri Charan

I'm a B.Tech student in Data Science and AI at IIIT Bangalore (2024 to 2028). I build ML systems and backend tools, and I fix bugs in open source projects.

**Projects**

- [Inji Interoperability Playground](https://github.com/car-ui/Inji-Interop-Playground): won MOSIP Decode 2026, 1st of 787 teams, USD 2,000. Digital ID wallets from different vendors often fail to work together. This tool sends one credential through an issuer, a wallet and a verifier, and shows which step broke. Built in a team of 4. [Live demo](https://inji-interop-playground.onrender.com)
- [ML Failure Lab](https://github.com/sricharanreddycheruku/ml-failure-lab): 27 small bugs that make ML scores look better than they are, each with a fix and a test. I started it and maintain it, and more than 25 other people have had pull requests merged. Try it with `pip install ml-failure-lab`.
- [repose](https://github.com/sricharanreddycheruku/repose-track-c): turns one photo of a person into a 3D model that can be moved into new poses, with no training. On 34 photos in 16 poses each, clothing points that sink into the body fell from 22.7% with the standard tool (8.4% with its best variant) to 0.02%. Built in a team of 2. [Report](https://github.com/sricharanreddycheruku/repose-track-c/blob/main/report/main.pdf)
- [Tiny Aya hallucination guard](https://github.com/sricharanreddycheruku/tiny-aya-hallucination-guard): question answering in English, Telugu, Bengali and Swahili that says nothing when it is probably wrong. On 1,721 unseen questions, wrong answers fell from 48.6% to 6.6%. The cost is that it answers only 46% of them. Built in a team of 3.
- [Deepfake face detection](https://github.com/sricharanreddycheruku/lowfps-deepfake): 8 models voting on whether a face is fake. The 4 base models together scored 0.908 ROC-AUC in cross-validation on 7,000 faces, and 0.902 on the worst of 22 kinds of image damage. Built in a team of 3.
- [Sangha Bol](https://github.com/sricharanreddycheruku/sangha-bol): women's savings groups say their monthly meeting out loud in Telugu, Hindi or English, and it writes the account books and reads each line back. Not yet tested with real groups. Built in a team of 3. [Live app](https://sangha-bol-live.onrender.com)

**Open source**

[45+ merged pull requests](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Asricharanreddycheruku+-user%3Asricharanreddycheruku&type=pullrequests) in more than 30 projects, mostly bug fixes with tests. A few of them:

- [prometheus/client_golang](https://github.com/prometheus/client_golang/pull/2171): a stuck Graphite server could block a metrics push forever
- [urfave/cli](https://github.com/urfave/cli/pull/2467): `--enabled=` with an empty value turned the flag on
- [go-chi/chi](https://github.com/go-chi/chi/pull/1213): copying an empty body sent a 200 before the handler could choose a status
- [rs/zerolog](https://github.com/rs/zerolog/pull/817): large sampling rates crashed logging on 32-bit systems

**Also**

- Research intern at IIIT Bangalore, summer 2026: mapped land cover in Chennai for 2010 and 2025 from Landsat images
- Top 5 finalist in Developer Tools & Infra, Rack It Up 2026, a national 48-hour hackathon, with [BhashaKit](https://github.com/car-ui/bhashakit): it checks app translations in 6 Indian languages on every pull request
- National Semi-finalist, Flipkart GRiD 8.0
- Top 50 finalist, AI for Bharat Hackathon 2026
- Top 500 finalist, India Runs on Voice by Scaler and Wispr Flow, with Sangha Bol

I'm looking for ML and software engineering internships. [LinkedIn](https://www.linkedin.com/in/sri-charan-reddy-cheruku-a15850333/) or [email](mailto:cherukusricharanreddy@gmail.com)
