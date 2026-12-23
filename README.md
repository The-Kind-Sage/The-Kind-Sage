<div align="center">

<img width="100%" height="260" alt="Rohit Chand, AI researcher and developer in Kathmandu, Nepal" src="https://github.com/user-attachments/assets/f70b2579-46eb-441a-bb1b-a688e844b16e" />

# Rohit Chand: AI Researcher and Developer in Nepal

<img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=700&size=21&duration=2500&pause=800&color=58A6FF&center=true&vCenter=true&width=750&height=45&lines=Landslide+detection+from+satellite+imagery;Flood+mapping+with+radar+and+deep+learning;Food+price+forecasting+for+Nepal;Computer+Science+(AI)+%40+Taylor's+University" alt="Landslide detection, flood mapping and food price forecasting with deep learning" />

<a href="https://rohitchand.me"><img src="https://img.shields.io/badge/Portfolio-rohitchand.me-E2401C?style=for-the-badge&labelColor=161b22" alt="Rohit Chand's portfolio, rohitchand.me"/></a> <a href="https://www.linkedin.com/in/royal-rohit-chand/"><img src="https://img.shields.io/badge/LinkedIn-Rohit%20Chand-0A66C2?style=for-the-badge&labelColor=161b22" alt="Rohit Chand on LinkedIn"/></a> <a href="https://huggingface.co/The-Kind-Sage"><img src="https://img.shields.io/badge/Hugging%20Face-The--Kind--Sage-FFD21E?style=for-the-badge&logo=huggingface&logoColor=white&labelColor=161b22" alt="Rohit Chand on Hugging Face"/></a> <a href="https://orcid.org/0009-0004-2778-2660"><img src="https://img.shields.io/badge/ORCID-0009--0004--2778--2660-A6CE39?style=for-the-badge&logo=orcid&logoColor=white&labelColor=161b22" alt="Rohit Chand's ORCID iD"/></a> <a href="https://www.instagram.com/the_kind_sage"><img src="https://img.shields.io/badge/Instagram-%40the__kind__sage-E4405F?style=for-the-badge&logo=instagram&logoColor=white&labelColor=161b22" alt="Rohit Chand on Instagram"/></a> <img src="https://img.shields.io/badge/Discord-the__kind__sage-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=161b22" alt="Discord username: the_kind_sage"/>

</div>

I'm **Rohit Chand** (The Kind Sage), an AI researcher and computer science student in **Kathmandu, Nepal**. I build deep learning models for problems Nepal faces every year: landslides, floods and food prices. I'm studying for a Bachelor of Computer Science, specialising in artificial intelligence, at IIMS College (Taylor's University), and I teach coding part-time at Gyanodaya Secondary School.

## Featured AI projects

| Project | What it does | Tested result | Links |
| --- | --- | --- | --- |
| **[COSMOEYE](https://github.com/The-Kind-Sage/COSMOEYE)** | Detects landslides in Sentinel-2 satellite imagery with a PyTorch U-Net, flags roads that are probably blocked and writes reports in English and Nepali. Runs offline. | F1 44.0%, IoU 28.2% on landslide events it had never seen | [Live app](https://cosmoeye.streamlit.app/) · [Case study](https://rohitchand.me/work/cosmoeye/) |
| **[VARUNASTRA](https://github.com/The-Kind-Sage/VARUNASTRA)** | Maps flood water from Sentinel-1 radar and Sentinel-2 imagery with a U-Net, including a version trained to cope with cloud. | Water IoU 0.843 on clear images; 0.826 for the cloud-tolerant version | [Live app](https://varunastra.streamlit.app/) · [Case study](https://rohitchand.me/work/varunastra/) |
| **[NFPPUMLDL](https://github.com/The-Kind-Sage/NFPPUMLDL)** | Forecasts food prices in Nepal three months ahead with a Temporal Fusion Transformer and World Food Programme data. | Average error NPR 17.59; a "no change" forecast still does better, at NPR 11.03 | [Live app](https://nfppumldl.streamlit.app/) · [Case study](https://rohitchand.me/work/nepal-food-prices/) |

**Also on this profile:** [website design samples](https://github.com/The-Kind-Sage/Website_Samples) in React, [RESTHRU](https://github.com/The-Kind-Sage/RESTHRU), a restaurant management system in Next.js, and [AgenticRAG-Assistant](https://github.com/The-Kind-Sage/AgenticRAG-Assistant), a document assistant at the design stage.

## Published research

**[Beyond AI Buzzwords: A Descriptive Content Analysis of AI Strategic Positioning in Indian Technology Firms](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7591038)**, by Prajwal Chand and Rohit Chand. SSRN, October 2026.

All 18 listed firms in the study named a concrete AI project, but only 44.4% reported a measured result. The paper ends with a screening framework Nepalese banks can use when choosing AI vendors.

## Questions and answers

### Can AI detect landslides in Nepal from satellite images?

Yes, as a first screening step. COSMOEYE compares Sentinel-2 images from before and after an event and marks the pixels that slid. On unseen events it found 44.1% of landslide pixels, and 44.0% of the pixels it flagged were correct, so a specialist should confirm every detection. I led the team of four students who built it. [How it works](https://rohitchand.me/writing/ai-landslide-detection-nepal/)

### How do you map a flood through monsoon cloud?

With radar. Sentinel-1 radar passes through cloud, day or night, and calm water looks dark to it. In VARUNASTRA's tests, a model trained to cope with missing optical images beat radar alone up to about 75% cloud cover. Beyond that, radar alone was better. [Full results](https://rohitchand.me/writing/flood-mapping-nepal-satellite-radar/)

### Can AI predict food prices in Nepal?

Partly. NFPPUMLDL beats a "same month last year" forecast, but not the simple rule that prices will stay the same. It is useful for exploring 25 years of prices and seeing a rough direction, not for planning a budget. [The numbers](https://rohitchand.me/writing/ai-food-price-prediction-nepal/)

### How can I work with Rohit Chand?

Send project, research or internship enquiries through [rohitchand.me/contact](https://rohitchand.me/contact/).

## Tech stack

- **AI and data:** Python, PyTorch, TensorFlow, scikit-learn, OpenCV, Anaconda
- **Languages:** Java, C++, C#, JavaScript, TypeScript, Bash
- **Web and databases:** Next.js, React, Node.js, Express, HTML, CSS, MySQL, MongoDB
- **Tools:** Git, GitHub, VS Code, Linux, Docker, Postman
- **Design:** Figma, Photoshop, Premiere Pro, Illustrator

<div align="center">

<img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,scikitlearn,opencv,anaconda,java,cpp,cs,js,ts,bash,nextjs,react,nodejs,express,html,css,mysql,mongodb,git,github,vscode,linux,docker,postman,figma,ps,pr,ai&theme=dark&perline=15" alt="Icons for the tools listed above" />

</div>

## GitHub activity

<div align="center">

<img src="https://github.com/user-attachments/assets/b5902115-a0d5-4542-9185-28083502888c" width="260" alt="Black cat typing on a laptop"/>

<br/><br/>

<img src="https://github-readme-stats.vercel.app/api?username=The-Kind-Sage&show_icons=true&theme=radical&hide_border=true&title_color=58a6ff&icon_color=39d353&text_color=adbac7&bg_color=0d1117&count_private=true" alt="Rohit Chand's GitHub statistics" width="410"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=The-Kind-Sage&layout=compact&theme=radical&hide_border=true&title_color=58a6ff&text_color=adbac7&bg_color=0d1117" alt="Rohit Chand's most used programming languages" width="370"/>

<img src="https://github-readme-streak-stats.herokuapp.com?user=The-Kind-Sage&theme=radical&hide_border=true&background=0d1117&stroke=58a6ff&ring=58a6ff&fire=ff5f56&currStreakLabel=58a6ff" alt="Rohit Chand's GitHub contribution streak" width="790"/>

<img width="800" height="150" alt="Snake animation over Rohit Chand's contribution graph" src="https://github.com/user-attachments/assets/a4ad4415-9928-4ede-a2f6-42eca7a1f0a4" />

<img width="100%" height="140" alt="" src="https://github.com/user-attachments/assets/d503361b-0f88-47cd-9c4b-fcede4e2612e" />

<sub>Made by <b>Rohit Chand</b> · <i>"I Have No Enemy"</i></sub>

</div>
