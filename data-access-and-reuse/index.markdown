---
layout: page
title: Data Access and Reuse
permalink: /data-access-and-reuse/
nav_exclude: true
---

{% include styles/styles-common.css.html %}
{% include_relative styles-local.html %}

<div class="section-header page-title"><h4>Data Access and Reuse</h4></div>

<div class="documentation-layout">
  <nav class="toc-container" aria-label="Data access and reuse contents">
    <button class="toc-toggle" type="button" aria-expanded="false" aria-controls="reuse-contents">Table of Contents<span class="toc-toggle-symbol" aria-hidden="true">+</span></button>
    <div class="toc-content" id="reuse-contents">
      <h4>Table of Contents</h4>
      <ul>
        <li><a href="#repositories">GitHub repositories</a></li>
        <li><a href="#reuse">Using The 1520s Project Editions</a></li>
        <li><a href="#commercial-use">Commercial use and AI training</a></li>
      </ul>
    </div>
  </nav>

  <div class="main-content">
    <h2 id="repositories">GitHub repositories</h2>
    <section>
      <div class="reuse-repositories">
      <h3><a href="https://github.com/benory/1520s-project-scores">Scores</a></h3>
      <ul>
        <li><strong>Contents:</strong> Humdrum encodings, Sibelius and MuseScore files, and available texts. The Humdrum files are used to generate the score downloads on work pages.</li>
        <li><strong>License:</strong> <a class="reuse-license" rel="license" href="https://creativecommons.org/licenses/by-nc/4.0/"><img src="{{ '/images/creative-commons.svg' | relative_url }}" alt="" width="22" height="22"> CC BY-NC 4.0</a> (<a href="https://github.com/benory/1520s-project-scores/blob/main/LICENSE.txt">repository license</a>). Check individual scores for additional copyright notices and licenses.</li>
      </ul>
      <h3><a href="https://github.com/benory/1520s-project-website">Website and metadata</a></h3>
      <ul>
        <li><strong>Contents:</strong> website files and <a href="https://github.com/benory/1520s-project-website/tree/main/_includes/metadata">JSON datasets</a> describing works, composers, sources, modern editions, and project statistics.</li>
        <li><strong>License:</strong> <a class="reuse-license" rel="license" href="https://creativecommons.org/licenses/by-nc/4.0/"><img src="{{ '/images/creative-commons.svg' | relative_url }}" alt="" width="22" height="22"> CC BY-NC 4.0</a> (<a href="https://github.com/benory/1520s-project-website/blob/main/LICENSE">repository license</a>).</li>
      </ul>
      </div>
      <p>See the <a href="{{ '/documentation/#download-data' | relative_url }}">documentation</a> for download instructions and file formats.</p>
    </section>

    <h2 id="reuse">Using The 1520s Project Editions</h2>
    <section>
      <p>You can use the scores for noncommercial teaching, research, and apps, including sharing excerpts and adapting the encodings, under the licenses above.</p>
      <p>When sharing scores or excerpts:</p>
      <ul>
        <li><strong>Credit</strong> The 1520s Project.
          <div class="reuse-citations">
            <p class="reuse-citation-explanation">For the whole project:</p>
            <p class="reuse-citation">Benjamin Ory, ed., <em>The 1520s Project</em>, <a href="https://1520s-project.org/">https://1520s-project.org</a>.</p>
            <p class="reuse-citation-explanation">Or, for an individual work, for example:</p>
            <p class="reuse-citation">Nicolas Gombert, “Suscipe verbum,” in <em>The 1520s Project</em>, ed. Benjamin Ory, <a href="https://1520s-project.org/work/?id=Gom2003">https://1520s-project.org/work/?id=Gom2003</a>.</p>
          </div>
        </li>
        <li><strong>Name</strong> any editor other than Benjamin Ory credited in the <code>!!!YEC:</code> copyright line near the end of the Humdrum file.</li>
        <li><strong>Link</strong> to the applicable Creative Commons license.</li>
        <li><strong>Provide</strong> a link to the relevant work page.</li>
      </ul>
      <p>Some scores were contributed by other scholars or draw on published editions. Check each score’s credits and license; additional permission from the contributor, editor, or publisher may be needed.</p>
      <h3 id="updates">Updating your scores</h3>
      <p>We continually correct and improve the scores. If you download them for your own use or for an app, we ask you to check the repository regularly and update your copies when corrections are available. Update any examples, search results, or statistics affected by those corrections, too. If you maintain an app, check for updates before releasing a new version.</p>
      <details>
        <summary>Instructions for apps and automated tools</summary>
        <p>Build a recurring update check into your app’s maintenance process, and run it before each release. Use the <code>main</code> branch of <a href="https://github.com/benory/1520s-project-scores">the score repository</a>. Keep this source copy unmodified and store your own edits separately.</p>
        <p>Download the source copy once:</p>
        <pre class="documentation-command"><code>git clone --branch main https://github.com/benory/1520s-project-scores.git</code></pre>
        <ol>
          <li><strong>Record the starting version.</strong> Save the commit used for the app’s current data. For the first import, process all scores.</li>
          <li><strong>Get the latest files.</strong> Update the source copy and download a fresh <a href="https://raw.githubusercontent.com/benory/1520s-project-website/main/_includes/metadata/works.json">works.json</a>. Record the metadata retrieval date.</li>
          <li><strong>Find changes.</strong> Compare the saved commit with the updated source. Include added, modified, renamed, and removed files. The commands below compare the versions immediately before and after an update; if your app uses an older version, compare against its saved commit instead.</li>
          <li><strong>Update the app.</strong> Import new and corrected scores, update renamed paths, and remove withdrawn scores from the current collection. Rebuild affected examples, searches, and statistics. Recheck credits and license notices.</li>
          <li><strong>Preserve your edits.</strong> Review how corrections affect any local adaptations before applying them. Keep older research snapshots separately and label their versions.</li>
          <li><strong>Record completion.</strong> After a successful import and rebuild, save the new commit and check date. If an update fails, retain the previous working data and report the failure.</li>
        </ol>
        <p>Run this block in one shell session to update the source copy and list changed Humdrum files:</p>
        <pre class="documentation-command"><code>scores_before=$(git -C 1520s-project-scores rev-parse HEAD)
git -C 1520s-project-scores pull --ff-only origin main &amp;&amp;
  git -C 1520s-project-scores diff --name-status --find-renames "$scores_before" HEAD -- humdrum/</code></pre>
        <p>In <code>works.json</code>, match records by <code>ID</code>, since filenames may change. The <code>Humdrum URL</code> field links to each score. To download the raw file, replace <code>https://github.com/benory/1520s-project-scores/tree/main/</code> with <code>https://raw.githubusercontent.com/benory/1520s-project-scores/main/</code>.</p>
      </details>
    </section>

    <h2 id="commercial-use">Commercial use and AI training</h2>
    <section>
      <p>The CC BY-NC license does not authorize commercial use, but we welcome inquiries about a paid license for commercial AI training. Please <a href="mailto:the1520sproject@gmail.com">contact us</a> with a description of the material and intended use.</p>
    </section>
  </div>
</div>

{% include_relative scripts-local.html %}
