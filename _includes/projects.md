<div class="projects-grid">

  <article class="project-card">
    <a class="project-card-media" href="{{ site.baseurl }}/retail-electricity-ripoff/">
      <img src="{{ site.baseurl }}/images/projects/retail-electricity.png" alt="Chart comparing Maine retail electricity supplier prices with the standard offer" width="1600" height="900">
    </a>
    <div class="project-card-body">
      <p class="project-meta">2015 to present</p>
      <h3><a href="{{ site.baseurl }}/retail-electricity-ripoff/">Cost analysis for Maine's residential retail electricity suppliers</a></h3>
      <p>Developed a data pipeline and framework for comparing Maine retail electricity supplier prices with the state's standard offer. The Maine Public Utilities Commission validated the framework and adopted it in their own study. The analysis found Maine customers could have saved $180.5 million from 2012 to 2024. Initial work at the Bangor Daily News was manual and visualized in Tableau. The updated project uses dlt for ingestion, dbt for transformations, and Observable for interactive visualizations.</p>
    </div>
  </article>

  <article class="project-card">
    <a class="project-card-media" href="https://github.com/darrenfishell/newspaper-jobs">
      <img src="{{ site.baseurl }}/images/projects/newspaper-jobs-trends.png" alt="Chart of statewide newspaper publishing job trends" width="1600" height="1199" loading="lazy">
    </a>
    <div class="project-card-body">
      <p class="project-meta">August 2025</p>
      <h3><a href="https://github.com/darrenfishell/newspaper-jobs">Newspaper jobs in freefall</a></h3>
      <p>Formalized a data pipeline for statewide payroll jobs data from the U.S. Bureau of Labor Statistics Quarterly Census of Employment and Wages. The project includes visualizations of newspaper publishing jobs, a subject I previously reported on for the <a href="https://themainemonitor.org/the-growing-crisis-in-the-maine-newspaper-industry/">Maine Monitor</a>.</p>
    </div>
  </article>

  <article class="project-card">
    <div class="project-card-media project-card-media--stat" aria-hidden="true">
      <span class="project-stat-value">0.535</span>
      <span class="project-stat-label">silhouette score across 3.6 million embedded sentences</span>
    </div>
    <div class="project-card-body">
      <p class="project-meta">September 2024 to present</p>
      <h3><a href="https://github.com/darrenfishell/maine-legislative-interpreter">Semantic similarity analysis in Maine legislative testimony</a></h3>
      <p>Built an end-to-end pipeline for 20,000+ bills with semantic clustering and a vector embedding system for 3.6 million sentences using HuggingFace transformers. Created vector search in DuckDB for real-time similarity queries, enabling analysis of testimony influence patterns for Sierra Club advocacy.</p>
    </div>
  </article>

  <article class="project-card">
    <div class="project-card-media project-card-media--stat project-card-media--stat-alt" aria-hidden="true">
      <span class="project-stat-value">PPP</span>
      <span class="project-stat-label">bias detection with multi-source regression</span>
    </div>
    <div class="project-card-body">
      <p class="project-meta">January 2022 to June 2022</p>
      <h3><a href="https://github.com/darrenfishell/ppp_lending_analysis">Bias detection in Paycheck Protection Program funding</a></h3>
      <p>Identified statistically significant biases in PPP loan distribution during COVID-19 by integrating multiple data sources and applying regression modeling that controlled for rural-urban differences and industry concentration.</p>
      <p>Group project originally written in R and refactored in Python in the repository above.</p>
    </div>
  </article>

  <article class="project-card">
    <div class="project-card-media project-card-media--stat project-card-media--stat-third" aria-hidden="true">
      <span class="project-stat-value">90%</span>
      <span class="project-stat-label">lower annual development costs</span>
    </div>
    <div class="project-card-body">
      <p class="project-meta">January 2024 to December 2025</p>
      <h3>Improving data quality and the data model for healthcare client deliverables</h3>
      <p class="project-subhead">Crossover and Disproportionate Share Hospital reporting</p>
      <p>Refactored a brittle Perl and VBA pipeline with Python ETL for Medicare EDI 835 files and PDF remittance advice, using pattern-based extraction, DuckDB storage, and SQL view transformations. Cut annual development costs by 90% while improving modularity, speed, and data quality.</p>
    </div>
  </article>

</div>
