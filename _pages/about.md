---
permalink: /
title: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---



<br>
{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

Hello, I am Amit Roy.<br> <br>


<p align="justify"> 
I am a PhD student at <a href="https://www.cs.purdue.edu/">Purdue Computer Science</a>, working on LLM-based post-training for personalized applications e.g. social media personalization, personalized ranking and personalized NLQA from conversational data. <br><br> 
  
Recently, I have been interested in how the reasoning capabilities of language models of different kinds, e.g., autoregressive/diffusion-based models, can be utilized to address different real-world problems with popular post-training methods, e.g., in-context learning, Retrieval Augmented Generation (RAG), context-engineering, test-time scaling, base-model sampling, instruction tuning/Supervised Fine-Tuning (SFT) and Reinforcement Learning (RL)-based fine-tuning/alignment methods, e.g., DPO/PPO/GRPO algorithms,  etc.  <br><br> 

Besides, I contributed to generative AI projects at <a href="https://www.amazon.science/author/amit-roy">Amazon</a> with the Prime Video and Personalization Discovery Team for personalized reranking of retrieved videos from user queries using reinforcement learning, and the Finance Technology (FinTech) team for accurate information retrieval from multiple structured documents e.g., multiple spreadsheets, through natural language instructions using RAG for metadata retrieval and code-based LLM Agents. In addition, I have first hand experience of developing deep learning architectures for real-life applications, specifically involving LLMs and Graph Machine Learning architechtures. <br><br> 

Being a self-motivated individual, I aim to understand the intuition behind the mathematical formulations of different application-guided research problems and their solutions, to develop interpretable, correct, time- and memory-efficient implementations of scientific ideas in real-quick time.  <br><br> 
</p>



<details>
  <summary> <strong> Past Experiences and Education ...</strong> </summary>


  <p align="justify"> 
Before joining Purdue CS in the Fall of 2022, I worked as a research assistant in the <a href="https://agencylab.github.io/">Artificial Intelligence and Cybernetics Lab (AGenCy Lab)</a> at the <a href="http://www.cse.iub.edu.bd/">Department of Computer Science and Engineering</a>, <a href="http://www.iub.edu.bd/" >Independent University Bangladesh</a> where I worked on several research projects related to deep learning on graph data supported by ICT Division, Government of Bangladesh. Thanks to my supervisors <a href="https://scholar.google.com/citations?user=OqlqQTwAAAAJ&hl"> Dr. Amin Ahsan Ali</a> and <a href="https://scholar.google.com/citations?user=qc0_e18AAAAJ&hl"> Dr. AKM Mahbubur Rahman</a>. Also, I have experience working as a software engineer at <a href="http://www.tigerit.com/"> Tiger IT Bangladesh Limited</a> where I worked on applied computer vision projects from real-time video data. </p>


       
<!-- <p align="justify"> In AGenCy Lab, I published works on node and graph classification problems as well as Spatio-temporal traffic forecasting using GNNs in PAKDD - 2021 and IJCNN - 2021. Thanks to my supervisors <a href="http://www.cse.iub.edu.bd/faculties/53"> Dr. Amin Ahsan Ali</a> and <a href="http://www.cse.iub.edu.bd/faculties/56"> Dr. AKM Mahbubur Rahman</a> </p> -->

<p align="justify">I received my Bachelor of Science (B.Sc) degree in Computer Science and Engineering from the University of Dhaka, Dhaka, Bangladesh in August 2020 and <b> secured the 1<sup>st</sup> position in the class of 2019.</b> In my undergraduate days, I was involved in competitive programming and solved 1000+ problems in different online judges [<a href="https://www.stopstalk.com/user/profile/amitroy7781">stopstalk profile</a>]. My undergraduate research topic was Utility-based Graph Mining, supervised by 
<a href="https://scholar.google.fr/citations?hl=en&user=0huuef0AAAAJ"> Dr. Chowdhury Farhan Ahmed</a> and  <a href="https://scholar.google.com/citations?user=UD5-rcAAAAAJ&hl"> Md. Ashraful Islam  </a>. </p>


</details>
   

<!--
# 📰 News

<ul>


  <p align="justify">
    <li>  <strong> [May 2025] </strong> Worked as an Applied Scientist Intern in the Finance Technology team at <strong> Amazon </strong> for Summer 2025.  
    </li>
    <li>  <strong> [Dec 2024] </strong> LKD4DyTAG got accepted in the <strong>AAAI 2025 AI for Time Series Analysis (AI4TS) Workshop</strong>. 
    </li>
    <li>  <strong> [Oct 2023] </strong> GAD-EBM got accepted in the <strong>NeurIPS 2023 GLFRONTIERS Workshop</strong>. 
    </li>
    <li>  <strong> [Oct 2023] </strong> GAD-NR got accepted in the <strong> WSDM-2024</strong>.
    </li>
    <li><strong> [Aug 2022] </strong> 
      Started my grad school at <strong>Purdue Computer Science</strong>.
    </li>
  </p>
  

  <p align="justify">
    <li><strong> [Apr 2022] </strong> 
      Received <b><a href="https://www.purdue.edu/gradschool/fellowship/fellowship-resources-for-staff/managed-fellowships/recruitment-fellowships.html">Ross Fellowship</a></b> and selected for <b>Research Assistantship (RA)</b> position by the Purdue University - Computer Science.
    </li>
  </p>

</ul>  -->



# 📝 Publications 




<ul>

  <div class='paper-box'><div class='paper-box-image'><div><img src='images/grid_graph.png' alt="sym" width="100%"></div></div>
  <div class='paper-box-text' markdown="1">
  <li>
    <p align="justify">
    <b>Transformers Can Learn Connectivity in Some Graphs but Not Others</b> <br>
    <b>Amit Roy</b>, Abulhair Saparov<br>
    [<a href="https://github.com/amitroy7781/transformers_graph_connectivity" target="\_blank"> Code </a>]
    <img src="https://img.shields.io/github/stars/amitroy7781/transformers_graph_connectivity?style=social" alt="">
    </p>
  </li>
  </div>
  </div>

  <div class='paper-box'><div class='paper-box-image'><div><div class="badge">AI4TS AAAI '25</div><img src='images/LKD4DyTAG.png' alt="sym" width="100%"></div></div>
  <div class='paper-box-text' markdown="1">
  <li>
    <p align="justify">
    <b>LLM-driven Knowledge Distillation for Dynamic Text-Attributed Graphs</b> <br>
    <b>Amit Roy</b>, Ning Yan, Masood S. Mortazavi <br>
    AI4TS: AI for Time Series Analysis, AAAI2025<br>
    March 4th, 2025, Philadelphia, Pennsylvania, USA <br>
    [<a href="https://arxiv.org/abs/2502.10914" target="\_blank"> Paper </a>]
    [<a href="https://drive.google.com/file/d/1x27HTRFYZ4qFsc4_oGSRpqn2we66zO-h/" target="\_blank"> Poster </a>]
    [<a href="assets/bibfile/LKD4DyTAG.txt" target="\_blank"> BibTex </a>]  
    </p>
  </li>
  </div>
  </div>
  
  <div class='paper-box'><div class='paper-box-image'><div><div class="badge">WSDM '24</div><img src='images/gadnr.png' alt="sym" width="100%"></div></div>
  <div class='paper-box-text' markdown="1">
  <li>
    <p align="justify">
    <b>GAD-NR: Graph Anomaly Detection via Neighborhood Reconstruction</b> <br>
    <b>Amit Roy</b>, Juan Shu, Jia Li, Carl Yang, Olivier	Elshocht, Jeroen	Smeets, Pan	Li <br>
    The 17th ACM International Conference on Web Search and Data Mining (WSDM-2024) <br>
    March 4th-8th, 2024, Mérida, Yucatán, Mexico <br>
    [<a href="https://dl.acm.org/doi/10.1145/3616855.3635767"> Proceedings </a>]
    [<a href="https://arxiv.org/pdf/2306.01951.pdf" target="\_blank"> Paper </a>]
    [<a href="https://drive.google.com/file/d/1KMAFi2hhYFEpciEwfvrrSR72-BNGsKLS/view"> Poster </a>]
    [<a href="https://docs.google.com/presentation/d/1ZjVZuCaAEfq9A0AjZ77v8Axvx6xEBNWZY318G6VNAZA/edit?usp=sharing"> Presentation </a>]
    [<a href="https://github.com/Graph-COM/GAD-NR" target="\_blank"> Code </a>]
    [<a href="https://youtu.be/92QMdM6djtc" target="\_blank"> Video </a>]
    [<a href="https://docs.pygod.org/en/latest/generated/pygod.nn.GADNRBase.html#pygod.nn.GADNRBase" target="\_blank"> PyGod </a>]  
    [<a href="assets/bibfile/GADNR.txt" target="\_blank"> BibTex </a>]
    <img src="https://img.shields.io/github/stars/graph-com/GAD-NR?style=social" alt="">
    </p>
  </li>
  </div>
  </div>

  <div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS GLFrontiers '23</div><img src='images/gadebm.png' alt="sym" width="100%"></div></div>
  <div class='paper-box-text' markdown="1">
   <li>
    <p align="justify">
    <b>GAD-EBM: Graph Anomaly Detection using Energy-Based Models</b> <br>
    <b>Amit Roy</b>, Juan Shu, Olivier	Elshocht, Jeroen	Smeets, Ruqi Zhang, Pan	Li <br>
    New Frontiers in Graph Learning (GLFrontiers), NeurIPS Workshop 2023 <br>
    New Orleans, Louisiana, USA <br>
    [<a href="https://openreview.net/attachment?id=I5hf3opvgK&name=pdf" target="\_blank"> Paper </a>]
    [<a href="https://drive.google.com/file/d/1GjC6YFkWd_fblxA6SDIjwDA6o_aw6IWn/view?usp=sharing" target="\_blank"> Poster </a>]  
    [<a href="https://github.com/Graph-COM/GAD-EBM" target="\_blank"> Code </a>]
    [<a href="assets/bibfile/GADEBM.txt" target="\_blank"> BibTex </a>]  
    <img src="https://img.shields.io/github/stars/graph-com/GAD-EBM?style=social" alt="">  <br>
    </p>
  </li>
  </div>
  </div>

 </ul>
  
## Before joining Purdue CS:
 <ul>
  
  <div class='paper-box'><div class='paper-box-image'><div><div class="badge">IJCNN '21</div><img src='images/ustgcn.png' alt="sym" width="100%"></div></div>
  <div class='paper-box-text' markdown="1">
  <li>
    <p align="justify">
    <b>Unified Spatio-Temporal Modeling for Traffic Forecasting using Graph Neural Network</b> <br>
    <b>Amit Roy</b><sup>*</sup>, Kashob Kumar Roy<sup>*</sup>, Amin Ahsan Ali, M Ashraful Amin and A K M Mahbubur Rahman <br>
    The International Joint Conference on Neural Networks (IJCNN-2021),  Publisher: IEEE, <br>
    Virtual Event, July 18-22, 2021 <br>
    [<a href="https://ieeexplore.ieee.org/document/9533319" target="\_blank"> Proceedings </a>]
    [<a href="https://arxiv.org/abs/2104.12518" target="\_blank"> Paper </a>]
    [<a href="https://github.com/AmitRoy7781/USTGCN" target="\_blank"> Code </a>]
    [<a href="https://youtu.be/95EJAFOsUmY" target="\_blank"> Video </a>]
    [<a href="assets/bibfile/USTGCN.txt" target="\_blank"> BibTex </a>]
    <img src="https://img.shields.io/github/stars/AmitRoy7781/USTGCN?style=social" alt="">  
    </p>
  </li>
   </div>
  </div>
  
  
  <div class='paper-box'><div class='paper-box-image'><div><div class="badge">PAKDD '21</div><img src='images/sstgnn.png' alt="sym" width="100%"></div></div>
  <div class='paper-box-text' markdown="1">
  <li>
    <p align="justify">
    <b>SST-GNN: Simplified Spatio-temporal Traffic Forecasting Model using Graph Neural Network</b> <br>
    <b>Amit Roy</b><sup>*</sup>, Kashob Kumar Roy<sup>*</sup>, Amin Ahsan Ali, M Ashraful Amin and A K M Mahbubur Rahman, <br>
    The 25th Pacific-Asia Conference on Knowledge Discovery and Data Mining (PAKDD-2021), <br>
    Publisher: Springer,  May 11-14, 2021, Delhi, India (Virtual). <br>
    [<a href="https://link.springer.com/chapter/10.1007/978-3-030-75768-7_8" target="\_blank"> Proceedings </a>]
    [<a href="https://arxiv.org/abs/2104.00055" target="\_blank"> Paper </a>]
    [<a href="https://github.com/AmitRoy7781/SST-GNN" target="\_blank"> Code </a>]
    [<a href="https://youtu.be/Vl4P5IfbuE4" target="\_blank"> Video </a>]
    [<a href="assets/bibfile/SSTGNN.txt" target="\_blank"> BibTex </a>]
    <img src="https://img.shields.io/github/stars/AmitRoy7781/SST-GNN?style=social" alt="">      
  </p>
  </li>
  
  </div>
  </div>

  <div class='paper-box'><div class='paper-box-image'><div><div class="badge">IJCNN '21</div><img src='images/lnlgnn.png' alt="sym" width="100%"></div></div>
  <div class='paper-box-text' markdown="1">
  <li>
    <p align="justify">
    <b>Node Embedding using Mutual Information and Self-Supervision based Bi-level Aggregation</b> <br>
    Kashob Kumar Roy<sup>*</sup>, <b>Amit Roy</b><sup>*</sup>, Amin Ahsan Ali, M Ashraful Amin and A K M Mahbubur Rahman,<br>
    The International Joint Conference on Neural Networks (IJCNN-2021), Publisher: IEEE, <br>
    Virtual Event, July 18-22, 2021 <br>
    [<a href="https://ieeexplore.ieee.org/document/9533715" target="\_blank"> Proceedings </a>]
    [<a href="https://arxiv.org/abs/2104.13014" target="\_blank"> Paper </a>]
    [<a href="https://github.com/forkkr/LnL-GNN" target="\_blank"> Code </a>]
    [<a href="https://youtu.be/dVAm6GgIMzQ" target="\_blank"> Video </a>]
    [<a href="assets/bibfile/LNLGNN.txt" target="\_blank"> BibTex </a>]
    <img src="https://img.shields.io/github/stars/forkkr/LnL-GNN?style=social" alt="">    
  </p>
  </li>
  </div>
  </div>
  
  <div class='paper-box'><div class='paper-box-image'><div><div class="badge">IJCNN '21</div><img src='images/hibpool.png' alt="sym" width="100%"></div></div>
  <div class='paper-box-text' markdown="1">
  <li>
    <p align="justify">
    <b>Structure-Aware Hierarchical Graph Pooling using Information Bottleneck</b> <br>
    Kashob Kumar Roy<sup>*</sup>, <b>Amit Roy</b><sup>*</sup>, Amin Ahsan Ali, M Ashraful Amin and A K M Mahbubur Rahman <br>
    The International Joint Conference on Neural Networks (IJCNN-2021), Publisher: IEEE, <br> 
    Virtual Event, July 18-22, 2021 <br>
    [<a href="https://ieeexplore.ieee.org/document/9533778" target="\_blank"> Proceedings </a>]
    [<a href="https://arxiv.org/abs/2104.13012" target="\_blank"> Paper </a>]
    [<a href="https://github.com/forkkr/HIBPool" target="\_blank"> Code </a>]
    [<a href="https://youtu.be/L3amRKyaCsw" target="\_blank"> Video </a>]
    [<a href="assets/bibfile/HIBPool.txt" target="\_blank"> BibTex </a>]
    <img src="https://img.shields.io/github/stars/forkkr/HIBpool?style=social" alt="">      
  </p>
  </li>
  </div>
  </div>

  <div class='paper-box'><div class='paper-box-image'><div><div class="badge">APIN Journal '22</div><img src='images/ugmine_rmupruning.png' alt="sym" width="100%"></div></div>
  <div class='paper-box-text' markdown="1">
  <li>
    <p align="justify">
    <b>UGMINE: Utility-based Graph Mining</b> <br>
    Md. Tanvir Alam, <b>Amit Roy</b>, Chowdhury Farhan Ahmed, Md. Ashraful Islam, Carson K. Leung, <br>
    Applied Intelligence Journal,
    <b> Impact Factor: 5.086 </b> , Publisher: Springer, April 12, 2022 <br>
    [<a href="https://link.springer.com/article/10.1007/s10489-022-03385-8" target="\_blank"> Proceedings </a>]
    [<a href="https://drive.google.com/file/d/1X28IATu4Ee4myM6j0LMGSVMeqN8Aotpv/" target="\_blank"> Paper </a>]
    [<a href="https://github.com/tfahim15/UGMINE" target="\_blank">Code</a>]
    [<a href="assets/bibfile/UGMINE_journal.txt" target="\_blank"> BibTex </a>]
      <img src="https://img.shields.io/github/stars/tfahim15/UGMINE?style=social" alt="">
  </p>
  </li>
  </div>
  </div>
  
  <div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICDM UDML '21</div><img src='images/ugmine.png' alt="sym" width="100%"></div></div>
  <div class='paper-box-text' markdown="1">
  <li>
    <p align="justify">
    <b>Mining High Utility Subgraphs</b> <br>
    Md. Tanvir Alam, <b> Amit Roy</b>, Chowdhury Farhan Ahmed, Md. Ashraful Islam, Carson K. Leung,<br>
    UDML 2021: 4th Workshop on Utility Driven Mining and Learning @ICDM 2021, Publisher: IEEE <br> December 7, 2021, Auckland, New Zealand (Virtual) <br>
    [<a href="https://ieeexplore.ieee.org/document/9679947/" target="\_blank"> Proceedings </a>]
    [<a href="https://drive.google.com/file/d/1S7DcKlQQa1ur4hlD_tW1HOTpQQJ-NKDs/" target="\_blank"> Paper </a>]     [<a href="https://github.com/tfahim15/UGMINE" target="\_blank">Code</a>]
    [<a href="assets/bibfile/UGMINE_workshop.txt" target="\_blank"> BibTex </a>]
    <img src="https://img.shields.io/github/stars/tfahim15/UGMINE?style=social" alt="">      
  </p>
  </li>
  </div>
  </div>


  <div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEMIS '19 (Poster)</div><img src='images/igest_recognito.jpeg' alt="sym" width="100%"></div></div>
  <div class='paper-box-text' markdown="1">
  <li>
    <p align="justify">
    <b>iGest Recognito : Mobile App for sign language based communication</b> <br>
    <b> Amit Roy</b>,  Saif Mahmud, Tauhid Tanjim, Sarker Tanveer Ahmed Rumee, Md. Mofijul Islam <br>
     International conference on Emerging technologies in data Mining and Information Security (IEMIS), 2018, <br>  Kolkata, India.  
    [<a href="https://docs.google.com/presentation/d/1GZoKBmeiM-RHmjT7Iy-YgQ1SJGbBkPn4/" target="\_blank"> Poster </a>]
      [<a href="https://github.com/AmitRoy7781/iGestRecognito" target="\_blank">Code</a>]
    <img src="https://img.shields.io/github/stars/AmitRoy7781/iGestRecognito?style=social" alt="">       
  </p>
  </li>
  </div>
  </div>


</ul>

<sup>*</sup> indicates Equal Contribution

# 🎓 Education

<ul>
  <li>
    PhD Student in Department of Computer Science<br>
    Purdue University - West Lafayette, IN, USA <br>
    August, 2022 - Present <br>
    <a href="https://www.cs.purdue.edu/people/graduate-students/roy206.html" target="\_blank"> Grad School Webpage </a>
  </li>

  <li>
    Master of Science in Computer Science<br>
    Purdue University - West Lafayette, IN, USA <br>
    August, 2022 - May 2025 <br>
  </li>

  <li>
    B.Sc in Computer Science and Engineering<br>
    January, 2016 - January, 2020 <br>
    <strong> CGPA: 3.96 out of 4.00 (Class Rank: 1<sup>st</sup>) </strong> <br>
    University of Dhaka,
    Dhaka, Bangladesh <br>
      <a href="https://amitroy7781.github.io/Syllabus_2015-16.pdf" target="\_blank"> Undergraduate Curriculum </a>
  </li>

</ul>


# 💻 Experience

#  Industry Experience

<ul>
 <li>
    <strong>Applied Scientist Intern [May 2026 - Aug 2026]</strong> <br>
    Prime Video Personalization and Discovery, Amazon <br> Sunnyvale, California, United States <br>
    <strong>Project: Personalized Video Re-ranking via Reinforcement Learning with Criterion-Level Credit Assignment</strong>
  </li><br>

  <li>
    <strong>Applied Scientist Intern [May 2025 - Aug 2025]</strong> <br>
    Finance Technology, Amazon <br> Bellevue, Washington, United States <br>
    <strong>Project: Natural Language-based Question Answering from Multiple Spreadsheets via RAG and code-based LLM Agents</strong>
  </li><br>

  <li>
    <strong>ML Algorithm Intern [May 2024 - Aug 2024]</strong> <br>
    Futurewei Technologies 
    <br> Santa Clara/ San Jose, California, United States <br>
    <strong>Project: LLM-driven Knowledge Distillation for Dynamic Text-Attributed Graphs</strong>
  </li><br>

  <li>
    <b>Software Engineer [December 2020 - August 2022]</b> <br>
    Tiger IT Bangladesh Limited <br>
    Banani, Dhaka, Bangladesh 
  </li> 
  
</ul> 

#  Research Experience
<ul>

  <li>
    <strong>PhD Student [August 2022 - Present]</strong> <br>
    Department of Computer Science, Purdue University<br> 
    West Lafayette, Indiana, United States
  </li>

  
  <li>
    <strong>Research Assistant [Feb 2020 - June 2022]</strong> <br>
    Artificial Intelligence and Cybernetics Lab<br> 
    Independent University, Bangladesh 
    <br> Banani, Dhaka, Bangladesh
  </li>
</ul>

#  Teaching Experience
<b>Teaching Assistant, Department of Computer Science, Purdue University</b>
<ul>
  <li>
    <strong> </strong> 
    CS37300: Data Mining and Machine Learning, Spring 2027<br>
    Instructors: Prof. Mary Anne Smart, Prof. Steve Hanneke
  </li>
  
   <li>
    <strong> </strong> 
    CS37300: Data Mining and Machine Learning, Fall 2026<br>
    Instructors: Prof. Ruqi Zhang, Prof. Sotirios Nousias
  </li>
  
  <li>
    <strong> </strong> 
    CS37300: Data Mining and Machine Learning, Spring 2026<br>
    Instructors: Prof. Rajiv Khanna, Prof. Ruqi Zhang, Prof. Mary Anne Smart 
  </li>
  
   <li>
    <strong> </strong> 
    CS37300: Data Mining and Machine Learning, Fall 2025<br>
    Instructor: Prof. Dan Goldwasser 
  </li>
  
  <li>
    <strong> </strong> 
    CS37300: Data Mining and Machine Learning, Spring 2025<br>
    Instructors: Prof. Tianyi Zhang and Prof. Steve Hanneke
  </li>
  
  <li>
    <strong> </strong> 
    CS37300: Data Mining and Machine Learning, Fall 2024<br>
    Instructor: Prof. Dan Goldwasser
  </li>
  
  <li>
    <strong> </strong> 
    CS37300: Data Mining and Machine Learning, Spring 2024<br>
    Instructors: Prof. Steve Hanneke and Prof. Ruqi Zhang 
    
  </li>
  <li>
    <strong> </strong> 
    CS57800: Statistical Machine Learning, Fall 2023<br>
    Instructor: Prof. Ruqi Zhang 
    
  </li>
</ul>

# 🎖️ Honors and Awards
<ul>
  <li>
    <strong> Professor Dr. M. Lutfar Rahman Award</strong><br>
    Department of CSE, University of Dhaka<br>
    For securing the highest CGPA in the Bachelor of Science Final Examination of 2019 [<a href="https://drive.google.com/file/d/1sxPUDkev45Vouifbtavjl5-BvUFo7gtV/" target="\_blank"> Credentials </a>]  <br>
  </li>
  <li>
    <strong>University Grants Commission, Bangladesh Scolarship</strong><br>
    For holding the first position in the Bachelor of Science Final Examination of 2019 in the <br> Faculty of Engineering and Technology, University of Dhaka. [<a href="https://drive.google.com/file/d/1BsCjgStrawdL277Wg7xT9OUjwyuD34t1/" target="\_blank"> Credentials </a>] <br> 
  </li>
</ul>

#  📚 Reviewing Services
<ul>
   <li>
    WWW 2027, ICLR 2027, LOG 2025, ACL 2025, AI for Agents @ COLM 2025 , AI for Time Series @ AAAI 2025 
   </li>
</ul>

#  Misc

<ul>
   <li>
     Enjoy following and analyzing cricket, watching movies/tv-series, playing badminton, and card games.
   </li>
</ul>


<script type='text/javascript' id='clustrmaps' src='//cdn.clustrmaps.com/map_v2.js?cl=ffffff&w=300&t=n&d=KbAAVdH05WgIVyOJheLnVrNP3J7FZQz_OpwEcMjij9s'></script>
