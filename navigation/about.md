---
layout: post
title: About Me
permalink: /about/
comments: true
gallery_images:
  - file: ruhaan-outdoors-1.webp
    alt: Ruhaan taking a selfie outdoors under a bright blue sky
    caption: Outside under a bright blue sky.
    width: 620
    height: 826
  - file: ruhaan-outdoors-2.webp
    alt: Ruhaan taking a selfie outdoors wearing an Under Armour shirt
    caption: A sunny day outdoors.
    width: 620
    height: 826
---

<div class="about-page">

    <section class="profile-hero" aria-labelledby="profile-title">
        <p class="profile-kicker">Student developer · AP CSP · San Diego</p>
        <h1 id="profile-title">Building with code, curiosity, and <span>evidence.</span></h1>
        <p>
            I’m Ruhaan Bansal. I enjoy turning interests like tennis, Formula 1,
            and gaming into opportunities to learn design, algorithms, and
            software development. This page is both my story and a working
            example of accessible HTML, JavaScript DOM manipulation, and shared Sass.
        </p>
        <div class="profile-actions">
            <a class="profile-link primary" href="#current-focus">See what I’m building</a>
            <a class="profile-link" href="{{ '/github-pages-learning/' | relative_url }}">GitHub Pages guide</a>
            <a class="profile-link" href="https://github.com/ruhaanb622/portfolio">View source</a>
        </div>
    </section>

    <nav class="about-jump" aria-label="About page sections">
        <a class="jump-link" href="#story">Story</a>
        <a class="jump-link" href="#gallery">Gallery</a>
        <a class="jump-link" href="#interests">Interests</a>
        <a class="jump-link" href="#current-focus">Current focus</a>
        <a class="jump-link" href="#workflow">Workflow</a>
        <a class="jump-link" href="#goals">Goals</a>
        <a class="jump-link" href="#places">Places</a>
        <a class="jump-link" href="#roots">Roots</a>
        <a class="jump-link" href="#journey">Coding journey</a>
    </nav>

<section class="about-intro" id="story" aria-labelledby="story-heading" markdown="block">

## About Me {#story-heading}

I’m Ruhaan Bansal. I grew up in San Diego, and my family is originally from India. I first got into coding through **CSSE** as a freshman and now take **AP Computer Science Principles**.

For my AP CSP capstone, my team works with the **SFI Foundation**. I’ve worked on making motorsports safety specifications easier to find. I’m also interested in robotics, CAD, and the engineering behind Formula 1. Outside class, I play tennis and enjoy video games.

</section>


    <!-- PHOTO GALLERY -->
    <section class="photo-gallery" id="gallery" aria-labelledby="gallery-heading">
        <h2 id="gallery-heading">📷 Photo Gallery</h2>
        <p>A couple of moments from life outside the code editor.</p>
        <div class="ocs__grid ocs__grid--gallery ocs__grid--captioned">
            {% for photo in page.gallery_images %}
            <figure class="ocs__grid-cell">
                <div class="ocs__image-frame ocs__image-frame--cover">
                    {% assign image_path = '/images/about/' | append: photo.file %}
                    <img src="{{ image_path | relative_url }}"
                         alt="{{ photo.alt | escape }}"
                         width="{{ photo.width }}"
                         height="{{ photo.height }}"
                         loading="lazy">
                </div>
                <figcaption>{{ photo.caption | escape }}</figcaption>
            </figure>
            {% endfor %}
        </div>
    </section>


    <!-- INTEREST CARDS -->
    <div class="about-section" id="interests">
        <h2>Explore My Interests</h2>
        <p>Use the filters to focus the grid. Every card remains keyboard accessible and the layout adapts to smaller screens.</p>
        <div class="interest-toolbar" role="group" aria-label="Filter interests">
            <button class="filter-button" type="button" data-filter="all" aria-pressed="true">All</button>
            <button class="filter-button" type="button" data-filter="sport" aria-pressed="false">Sport</button>
            <button class="filter-button" type="button" data-filter="technology" aria-pressed="false">Technology</button>
            <button class="filter-button" type="button" data-filter="gaming" aria-pressed="false">Gaming</button>
        </div>
        <p class="sr-only" id="interest-status" aria-live="polite"></p>

    <div class="interest-grid" id="interest-grid">

        <!-- TENNIS -->
        <div class="interest-card" data-interest="sport">
            <img
                src="https://upload.wikimedia.org/wikipedia/commons/c/c9/Roger_Federer_%2826_June_2009%2C_Wimbledon%29.jpg"
                alt="Roger Federer playing at Wimbledon"
                loading="lazy"
            >

            <div class="interest-content">
                <h3>🎾 Tennis</h3>

                <p>
                    Tennis is one of my favorite sports.
                    I enjoy playing, competing, and improving my game.
                </p>
            </div>
        </div>


        <!-- FORMULA 1 -->
        <div class="interest-card" data-interest="sport">
            <img
                src="{{ '/images/verstappen-hamilton-rb16b-w12-clean.webp' | relative_url }}"
                alt="Max Verstappen in the RB16B racing Lewis Hamilton in the Mercedes W12"
                loading="lazy"
            >

            <div class="interest-content">
                <h3>🏎️ Formula 1</h3>

                <p>
                    I'm a big Formula 1 fan.
                    I like the racing, strategy, engineering,
                    speed, and technology behind the sport.
                </p>
            </div>
        </div>


        <!-- CODING -->
        <div class="interest-card" data-interest="technology">
            <img
                src="https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&q=85"
                alt="Laptop displaying programming code"
                loading="lazy"
            >

            <div class="interest-content">
                <h3>💻 Coding</h3>

                <p>
                    I started coding through CSSE during freshman year.
                    Now I'm continuing with AP CSP and working on
                    different coding projects.
                </p>
            </div>
        </div>


        <!-- GAMING -->
        <div class="interest-card" data-interest="gaming">
            <img
                src="https://images.unsplash.com/photo-1593305841991-05c297ba4575?auto=format&fit=crop&w=1200&q=85"
                alt="Gaming setup"
                loading="lazy"
            >

            <div class="interest-content">
                <h3>🎮 Video Games</h3>

                <p>
                    I like playing video games in my free time.
                    I enjoy both competitive games and games where
                    I can just chill and have fun.
                </p>
            </div>
        </div>

    </div>
    </div>

    <div class="focus-grid" id="current-focus">
        <section class="focus-card">
            <p class="profile-kicker">Current build direction</p>
            <h2>Tennis equipment recommender</h2>
            <p>
                My team is planning a tool that turns player experience, playing
                style, comfort needs, and budget into explainable racquet,
                string, and grip recommendations.
            </p>
            <div class="build-steps">
                <div class="build-step"><span>1</span><div><strong>Discover</strong><small>Define questions, product attributes, and transparent rules.</small></div></div>
                <div class="build-step"><span>2</span><div><strong>Build</strong><small>Create the data model, recommendation logic, and interface.</small></div></div>
                <div class="build-step"><span>3</span><div><strong>Validate</strong><small>Test edge cases, collect feedback, and document evidence.</small></div></div>
            </div>
        </section>

        <section class="timeline-card">
            <p class="profile-kicker">Learning timeline</p>
            <h2>From first code to team software</h2>
            <ul class="timeline-list">
                <li><strong>CSSE</strong><br>Started coding and learned to create with software.</li>
                <li><strong>Checkpoint 1</strong><br>Mapped one algorithm across pseudocode, Python, and JavaScript.</li>
                <li><strong>Ground 0</strong><br>Built a repeatable VS Code, Git, GitHub, Actions, and Pages workflow.</li>
                <li><strong>Next</strong><br>Move from individual evidence to a shared team product.</li>
            </ul>
        </section>
    </div>

    <!-- DEVELOPMENT WORKFLOW -->
    <section class="about-section" id="workflow" aria-labelledby="workflow-heading">
        <h2 id="workflow-heading">How I Build</h2>
        <p>
            My best work follows a repeatable process. Each stage leaves evidence
            that helps me explain the result, recover from mistakes, and improve
            the next version instead of treating a finished page as the whole story.
        </p>

        <div class="about-detail-grid ocs__grid ocs__grid--card">
            <article class="workflow-card ocs__grid-cell">
                <span class="workflow-number">01 · Plan</span>
                <h3>Define the purpose</h3>
                <p>I begin with the user, the required outcome, and the evidence needed for review.</p>
            </article>
            <article class="workflow-card ocs__grid-cell">
                <span class="workflow-number">02 · Build</span>
                <h3>Create in small steps</h3>
                <p>I use VS Code and focused changes so each part is understandable and testable.</p>
            </article>
            <article class="workflow-card ocs__grid-cell">
                <span class="workflow-number">03 · Debug</span>
                <h3>Investigate the cause</h3>
                <p>I compare expected and actual behavior, isolate the failure, and retest the correction.</p>
            </article>
            <article class="workflow-card ocs__grid-cell">
                <span class="workflow-number">04 · Verify</span>
                <h3>Publish with evidence</h3>
                <p>I review the diff, inspect GitHub Actions, test the live page, and document what changed.</p>
            </article>
        </div>

        <div class="about-detail-grid ocs__grid ocs__grid--card" aria-label="Skills and tools">
            <article class="skill-card ocs__grid-cell">
                <h3>Languages and logic</h3>
                <p>I practice expressing the same idea clearly across different environments.</p>
                <div class="skill-tags">
                    <span class="skill-tag">JavaScript</span>
                    <span class="skill-tag">Python</span>
                    <span class="skill-tag">Pseudocode</span>
                    <span class="skill-tag">Algorithms</span>
                </div>
            </article>
            <article class="skill-card ocs__grid-cell">
                <h3>Portfolio development</h3>
                <p>I combine readable content, semantic structure, responsive styling, and interaction.</p>
                <div class="skill-tags">
                    <span class="skill-tag">Markdown</span>
                    <span class="skill-tag">HTML</span>
                    <span class="skill-tag">Sass</span>
                    <span class="skill-tag">Jekyll</span>
                </div>
            </article>
            <article class="skill-card ocs__grid-cell">
                <h3>Engineering workflow</h3>
                <p>I connect local development to version history, automated builds, and live verification.</p>
                <div class="skill-tags">
                    <span class="skill-tag">VS Code</span>
                    <span class="skill-tag">Git</span>
                    <span class="skill-tag">GitHub</span>
                    <span class="skill-tag">Actions</span>
                </div>
            </article>
            <article class="skill-card ocs__grid-cell">
                <h3>Responsible AI use</h3>
                <p>I use AI for ideas and debugging, then rerun, compare, correct, and explain the output myself.</p>
                <div class="skill-tags">
                    <span class="skill-tag">Prompting</span>
                    <span class="skill-tag">Verification</span>
                    <span class="skill-tag">Reflection</span>
                </div>
            </article>
        </div>

        <p>
            The story is written in Markdown, HTML gives the page structure, and JavaScript
            loops over the location data to build the flag cards. An OCS class like
            <code>ocs__grid--card</code> applies a component in the markup, while the
            <code>card-grid</code> Sass mixin defines reusable layout rules. Jekyll compiles
            the Sass into the shared stylesheet used here and in the blog index.
        </p>

        <div class="evidence-links" aria-label="Development evidence">
            <a class="evidence-link" href="https://github.com/ruhaanb622/portfolio/issues/1">Checkpoint 1 evidence</a>
            <a class="evidence-link" href="https://github.com/ruhaanb622/portfolio/issues/2">Ground 0 evidence</a>
            <a class="evidence-link" href="{{ '/github-pages-learning/' | relative_url }}">GitHub Pages guide</a>
        </div>
    </section>

    <!-- NEXT GOALS -->
    <section class="about-section" id="goals" aria-labelledby="goals-heading">
        <h2 id="goals-heading">What I’m Working Toward</h2>
        <p>
            These goals move my portfolio from individual practice toward a
            collaborative product with transparent decisions and useful testing.
        </p>
        <div class="about-detail-grid ocs__grid ocs__grid--card">
            <article class="goal-card ocs__grid-cell">
                <span class="goal-status">Collaboration</span>
                <h3>Build with the team</h3>
                <p>Create a shared repository and backlog, divide ownership, and use review instead of completing every part alone.</p>
            </article>
            <article class="goal-card ocs__grid-cell">
                <span class="goal-status">Product</span>
                <h3>Prototype the recommender</h3>
                <p>Turn the tennis questionnaire into explainable racquet, string, and grip recommendation rules.</p>
            </article>
            <article class="goal-card ocs__grid-cell">
                <span class="goal-status">Communication</span>
                <h3>Explain decisions earlier</h3>
                <p>Share progress and blockers, ask for feedback sooner, and document why each important choice was made.</p>
            </article>
        </div>
    </section>


    <section class="about-section" id="places" aria-labelledby="places-heading">
        <h2 id="places-heading">Places in My Story</h2>
        <p>San Diego is home, India is part of my family’s story, and a Formula 1 road-trip itinerary took shape around Nevada and Utah.</p>
        <div id="grid_container" class="ocs__frame ocs__grid ocs__grid--card"></div>
    </section>

    <script>
        {
            const flagSource = "https://flagcdn.com/w160/";
            const places = [
                {
                    name: "California",
                    flag: "us-ca.png",
                    greeting: "Hey from California!",
                    description: "I was born and raised in San Diego."
                },
                {
                    name: "India",
                    flag: "in.png",
                    greeting: "Namaste from India!",
                    description: "My family is originally from India, and it’s an important part of my heritage."
                },
                {
                    name: "Nevada",
                    flag: "us-nv.png",
                    greeting: "Hello, Nevada!",
                    description: "The Las Vegas Grand Prix was the starting point for my road-trip itinerary."
                },
                {
                    name: "Utah",
                    flag: "us-ut.png",
                    greeting: "Hello, Utah!",
                    description: "Zion National Park was the Utah stop I picked for that same trip."
                }
            ];

            const grid = document.getElementById("grid_container");

            for (const place of places) {
                const card = document.createElement("article");
                card.className = "ocs__grid-cell";

                const flag = document.createElement("img");
                flag.className = "ocs__image-frame ocs__image-frame--thumbnail";
                flag.src = flagSource + place.flag;
                flag.alt = "Flag of " + place.name;
                flag.loading = "lazy";

                const greeting = document.createElement("h3");
                greeting.textContent = place.greeting;

                const description = document.createElement("p");
                description.textContent = place.description;

                card.append(flag, greeting, description);
                grid.append(card);
            }
        }
    </script>

    <script>
        (function () {
            const buttons = Array.from(document.querySelectorAll("[data-filter]"));
            const cards = Array.from(document.querySelectorAll("[data-interest]"));
            const status = document.getElementById("interest-status");

            function applyFilter(filter) {
                let visible = 0;

                cards.forEach((card) => {
                    const show = filter === "all" || card.dataset.interest === filter;
                    card.hidden = !show;
                    if (show) visible += 1;
                });

                buttons.forEach((button) => {
                    button.setAttribute(
                        "aria-pressed",
                        String(button.dataset.filter === filter)
                    );
                });

                status.textContent = visible + " interest cards displayed.";
            }

            buttons.forEach((button) => {
                button.addEventListener("click", () => {
                    applyFilter(button.dataset.filter);
                });
            });

            applyFilter("all");
        })();
    </script>
    <!-- ROOTS AND FAVORITES -->
    <div class="about-section" id="roots">
        <h2>Roots &amp; Favorites</h2>
        <p>San Diego is home, my Indian heritage is a big part of who I am, and paneer tikka masala with warm naan is my all-time favorite meal.</p>
        <div class="roots-grid">
            <article class="roots-card">
                <img src="https://images.unsplash.com/photo-1603725117928-6f09697f34aa?auto=format&amp;fit=crop&amp;w=1200&amp;q=85" alt="San Diego skyline across the bay" loading="lazy">
                <div class="roots-copy"><span>Born &amp; raised</span><h3>San Diego, California</h3><p>Sunny skies, the coast, and the city I have always called home.</p></div>
            </article>
            <article class="roots-card">
                <img src="https://images.unsplash.com/photo-1524492412937-b28074a5d7da?auto=format&amp;fit=crop&amp;w=1200&amp;q=85" alt="The Taj Mahal in India" loading="lazy">
                <div class="roots-copy"><span>My heritage</span><h3>Indian roots</h3><p>My family is originally from India, a culture I am proud to be connected to.</p></div>
            </article>
            <article class="roots-card">
                <img src="https://www.cookwithmanali.com/wp-content/uploads/2014/04/Paneer-Tikka-Masala-Recipe-676x1024.jpg" alt="Paneer tikka masala served with naan" loading="lazy">
                <div class="roots-copy"><span>Favorite food</span><h3>Paneer tikka masala + naan</h3><p>Rich, spicy, creamy, and even better with fresh naan.</p></div>
            </article>
        </div>
    </div>
    <!-- QUICK FACTS -->
    <div class="about-section">
        <h2>🙋 A Little More About Me</h2>

        <div class="quick-facts">
            <ul>
                <li>
                    🇮🇳 <strong>Background:</strong>
                    My family is originally from India
                </li>

                <li>
                    🌴 <strong>Home:</strong>
                    I was born and raised in San Diego
                </li>

                <li>
                    💻 <strong>Current Class:</strong>
                    AP Computer Science Principles
                </li>

                <li>
                    👨‍💻 <strong>Computer Science:</strong>
                    Took CSSE during freshman year
                </li>

                <li>
                    🎾 <strong>Sport:</strong>
                    Tennis
                </li>

                <li>
                    🏎️ <strong>Motorsport:</strong>
                    Formula 1
                </li>

                <li>
                    🎮 <strong>Free Time:</strong>
                    Playing video games
                </li>

                <li>
                    🚀 <strong>I Enjoy:</strong>
                    Coding, technology, and building projects
                </li>
            </ul>
        </div>
    </div>


    <!-- CODING JOURNEY -->
    <div class="about-section" id="journey">
        <h2>💻 My Coding Journey</h2>

        <p>
            My interest in computer science started during my freshman year
            when I took CSSE. I liked being able to use code to solve problems
            and create things of my own.
        </p>

        <p>
            Now I'm taking AP CSP and continuing to learn more about
            programming, algorithms, data, the internet, and how computer
            science is used in the real world.
        </p>

        <p>
            I want to keep improving my coding skills and build more projects
            as I learn.
        </p>
    </div>


    <!-- OUTSIDE CODING -->
    <div class="about-section">
        <h2>🎾 🏎️ 🎮 Outside of Coding</h2>

        <p>
            When I'm not coding, I like playing tennis, watching Formula 1,
            and playing video games.
        </p>

        <p>
            I enjoy the competition in tennis and gaming, and I like Formula 1
            because it combines racing with strategy, engineering,
            and technology.
        </p>
    </div>

</div>
