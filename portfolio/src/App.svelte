<script lang="ts">
    import Sec from "./lib/Sec.svelte";
    import Work from "./lib/Work.svelte";
    import uniq from "./assets/uniQ.png";
    import carelog_notes from "./assets/carelog_notes.png";
    import resumePdf from "./assets/Jhon_Ericsson_Ytac_resume.pdf";

    const langs: string[] = [
      "Dart",
      "Java",
      "JavaScript",
      "TypeScript",
      "Python",
      "Swift",
      "C++",
      "SQL"
    ];

    const dev: string[] = [
      "Flutter",
      "React",
      "Svelte",
      "Node.js",
      "Spring Boot",
      "Django",
      "FastAPI",
      "TailwindCss",
      "CSS",
      "Rest API",
      "MySQL",
      "SQLite",
      "MongoDB",
      "Firebase",
      "Hive"
    ];

    const tools: string[] = [
      "Git",
      "Github",
      "VS Code",
      "Zed",
      "Andriod Studio",
      "Postman",
      "Docker",
      "Linux",
      "Figma",
      "OOP",
      "DSA",
      "SDLC",
      "QA & Testing",
      "Debugging"
    ];

</script>

<Sec id="top" class="justify-between">
    <h1 class="font-bold font-sans text-3xl leading-[1.4]">jedy <span class="text-[#78952E]">.</span></h1>
    <nav class="font-medium font-sans mt-3 md:mt-0">
        <ul class="flex flex-row justify-between md:gap-5">
            <li><a href="#works" class="block py-3 px-2">Work</a></li>
            <li><a href="#about" class="block py-3 px-2">About</a></li>
            <li><a href="#toolkit" class="block py-3 px-2">Toolkit</a></li>
            <li><a href="#contact" class="block border-2 border-[#D6D8CC] py-3 px-2 rounded-lg">Let’s talk ↗</a></li>
        </ul>
    </nav>
</Sec>

<Sec class="gap-5">
    <div class="flex-1 lg:flex-6 flex flex-col lg:gap-5">
        <div class="leading-[1.4] font-medium font-sans text-xs w-fit rounded-full px-5 py-2 bg-[#E8EDD8]">● OPEN TO INTERNSHIPS</div>
        <h1 class="leading-[1.1] my-5 text-4xl lg:text-8xl font-medium font-sans ">Turning ideas into working software.</h1>
        <p class="leading-[1.65] font-normal font-sans text-[#64695F] lg:w-2/3">
            Hi, I’m Jhon Ericsson a computer science student specializing in software engineering.
            I build thoughtful applications, from the first sketch to the last commit.
        </p>
        <div class="flex flex-row mt-5 gap-2  font-medium font-sans leading-[1.4] lg:w-1/2">
            <button class="flex-1/2 bg-[#20241E] text-[#F6F5EF] py-5 rounded-xl cursor-pointer"><a href="#works">Explore my work ↓</a></button>
            <a href={resumePdf} download="Jhon_Ericsson_Ytac_resume.pdf" class="flex-1/2 py-5 rounded-xl border-2 border-[#D6D8CC] cursor-pointer text-center">Download résumé ↓</a>
        </div>
    </div>
    <div class="bg-[#252B25] rounded-2xl font-normal font-mono overflow-clip flex flex-1 lg:flex-4 flex-col">
        <div class="flex flex-row justify-between text-[#BAC2B2] text-sm px-5 py-5">
            <h1>● ● ●</h1>
            <h1>student.config.ts</h1>
        </div>
        <p class="px-5 pb-5 text-sm leading-[1.4] flex flex-col lg:text-lg gap-1 lg:gap-2.5">
            <span class="text-[#8E9C86]">// a little about me</span>
            <span class="text-[#E0E8D8]">const developer = {'{'}</span>
            <span class="text-[#D7FA74] ml-4">name: "Jhon Ericsson",</span>
            <span class="text-[#D7FA74] ml-4">focus: "Software Engineering",</span>
            <span class="text-[#D7FA74] ml-4">mindset: "Always learning",</span>
            <span class="text-[#E0E8D8] ml-4">enjoys: [</span>
            <span class="text-[#D7FA74] ml-8">"Clean architecture",</span>
            <span class="text-[#D7FA74] ml-8">"Solving real problems"</span>
            <span class="text-[#E0E8D8] ml-4">]</span>
            <span class="text-[#E0E8D8]">{'}'}</span>
        </p>
         <p class="mt-auto w-full bg-[#343D2E] text-[#D7FA74] text-sm px-5 py-2.5">
            ↳  learning → building → improving
        </p>
    </div>
</Sec>

<Sec class="leading-[1.4] font-normal font-mono text-sm gap-5">
    <hr class="border-0 h-px bg-[#64695F]">
    <h1 >COMPUTER SCIENCE / SOFTWARE ENGINEERING</h1>
    <a href="in">SCROLL TO EXPLORE  ↓</a>
</Sec>

<Sec id="works">
    <div class="flex flex-col">
        <div>
            <h3 class="leading-normal font-mono font-normal text-sm text-[#64695F]">01 / SELECTED WORK</h3>
            <h1 class="leading-[1.2] font-sans font-medium text-3xl md:text-4xl my-5">Built to solve. Designed to last.</h1>
            <h4 class="text-[#64695F] text-sm font-mono">SAMPLE PROJECTS · MAKE THESE YOURS</h4>
        </div>
        <div class="flex flex-col lg:flex-row lg:gap-20">
            <Work
                urlImage={uniq}
                title="UniQ"
                sub="Chat bot for universities"
                description="A multi-tenant plaform for universities to create and manage their very own chatbot."
                bg="bg-[#E2E7DA]"
                techStack={["Svelte", "TypeScript", "Python", "FastAPI", "Redis", "PostgreSQL", "Qdrant", "Gemini embeder"]}
                projectLink="https://github.com/p-ragudo/mseuf-rag"
                />
            <Work
                urlImage={carelog_notes}
                title="Carelog Notes"
                sub="Documenting patients"
                description="A documentation app for nursing students for recording their patients."
                bg="bg-[#E2E7DA]"
                techStack={["Dart", "Flutter", "Andriod", "iOS", "Hive"]}
                projectLink="https://carelog-note-website.vercel.app/#features"
                />
        </div>
    </div>
</Sec>

<Sec class="bg-[#20241E]" id="about">
    <div class="flex flex-col lg:py-10">
         <h3 class="leading-normal font-mono font-normal text-sm text-[#D7FA74]">02 / THE PERSON BEHIND THE PROJECTS</h3>
        <div class="flex flex-col md:flex-row md:gap-10">
            <div class="md:flex-1">
                <h1 class="leading-[1.2] font-sans font-medium text-3xl md:text-4xl lg:text-6xl my-5 text-[#F6F5EF]">Curious by nature. <br class="none lg:block"> Engineer in the making.</h1>
                <h4 class="text-[#BBC6B3] text-sm font-mono">LESS GUESSWORK. MORE “LET’S BUILD IT.”</h4>
            </div>
            <div class="md:flex-1 md:my-5">
                <p class="text-[#D6DDCF] lg:text-lg">
                    I’m drawn to the space where a good idea becomes something people can actually use.
                    As a computer science student, I’m developing the skills to build software that
                    is reliable, understandable, and useful.
                </p>
                <br>
                <p class="text-[#D6DDCF] lg:text-lg">
                    My approach is simple: understand the problem, break it down, and keep improving.
                    I care about readable code, thoughtful user experiences, and learning from the
                    people I build with.
                </p>
            </div>
        </div>
        <div class="flex flex-col md:flex-row md:gap-10 lg:text-2xl lg:mt-20">
            <div class="border-t border-[#51594B] py-3 md:flex-1">
                <h1 class=" font-medium text-[#F6F5EF]"><span class="font-mono text-[#D7FA74]">01</span> Start with the why</h1>
                <h2 class="text-[#BBC6B3]">Solve the right problem first.</h2>
            </div>
            <div class="border-t border-[#51594B] py-3 md:flex-1">
                <h1 class=" font-medium text-[#F6F5EF]"><span class="font-mono text-[#D7FA74]">02</span> Build with intention</h1>
                <h2 class="text-[#BBC6B3]">Keep it simple, testable, and clear.</h2>
            </div>
            <div class="border-t border-[#51594B] py-3 md:flex-1">
                <h1 class=" font-medium text-[#F6F5EF]"><span class="font-mono text-[#D7FA74]">03</span> Stay a student</h1>
                <h2 class="text-[#BBC6B3]">Every project is a chance to grow.</h2>
            </div>
        </div>
    </div>
</Sec>

<Sec id="toolkit">
    <div class="flex flex-col" >
        <div>
            <h3 class="leading-normal font-mono font-normal text-sm text-[#64695F]">03 / MY TOOLKIT</h3>
            <h1 class="leading-[1.2] font-sans font-medium text-3xl md:text-4xl lg:text-6xl my-5">The tools behind the work.</h1>
            <h4 class="text-[#64695F] text-sm font-mono">A GROWING STACK, NOT A FINISHED LIST.</h4>
        </div>
        <div class="flex flex-col md:flex-row md:gap-5">
            <div class="py-5 px-5 border border-[#64695F] rounded-2xl my-5 flex-1">
                <h1 class="font-medium text-xl lg:text-3xl"><span class="font-mono text-[#64793B]">{"{ }"}</span> Languages</h1>
                <h2 class="text-[#64695F] my-2.5">The Foundations</h2>
                <div class="flex flex-wrap gap-3">
                    {#each langs as lang}
                        <span class="text-[#41483B] bg-[#E7E9DF] px-2 py-0.5 rounded-md">{lang}</span>
                    {/each}
                </div>
            </div>
            <div class="py-5 px-5 border border-[#64695F] rounded-2xl my-5 flex-1">
                <h1 class="font-medium text-xl lg:text-3xl"><span class="font-mono text-[#64793B]">{"</>"}</span> Development</h1>
                <h2 class="text-[#64695F] my-2.5">From interface to API</h2>
                <div class="flex flex-wrap gap-3">
                    {#each dev as d}
                        <span class="text-[#41483B] bg-[#E7E9DF] px-2 py-0.5 rounded-md">{d}</span>
                    {/each}
                </div>
            </div>
            <div class="py-5 px-5 border border-[#64695F] rounded-2xl my-5 flex-1">
                <h1 class="font-medium text-xl lg:text-3xl"><span class="font-mono text-[#64793B]">{">_"}</span> Tools & practices</h1>
                <h2 class="text-[#64695F] my-2.5">How I bring it together</h2>
                <div class="flex flex-wrap gap-3">
                    {#each tools as tool}
                        <span class="text-[#41483B] bg-[#E7E9DF] px-2 py-0.5 rounded-md">{tool}</span>
                    {/each}
                </div>
            </div>
        </div>
    </div>
</Sec>

<Sec>
   <div class="flex flex-col">
       <div>
           <h3 class="leading-normal font-mono font-normal text-sm text-[#64695F]">04 / ALWAYS IN PROGRESS</h3>
           <h1 class="leading-[1.2] font-sans font-medium text-3xl md:text-4xl  lg:text-6xl my-5">Learning the fundamentals. Applying them.</h1>
           <h4 class="text-[#64695F] text-sm font-mono">A GROWING STACK, NOT A FINISHED LIST.</h4>
       </div>
       <div class="grid grid-cols-1 gap-5 md:grid-cols-2">
           <div class="py-5 px-5 bg-[#E8EADF] rounded-2xl my-5">
               <h3 class="font-mono text-xs lg:text-md">EDUCATION</h3>
               <h1 class="font-medium text-2xl my-2.5">Computer Science</h1>
               <h3 class="text-[#64695F]">Manuel S. Enverga University Foundation · 2027</h3>
               <h3>Specialization in Software Engineering</h3>
               <br>
               <p class="text-[#64695F]">
                   Relevant coursework: data structures & algorithms,
                   object-oriented programming, databases, and software design.
               </p>
           </div>
           <div class="py-5 px-5 border border-[#64695F] rounded-2xl my-5">
               <h3 class="font-mono text-xs lg:text-md">ON MY RADAR</h3>
               <h1 class="font-medium text-2xl my-2.5">What I’m exploring next</h1>
               <ul class="flex flex-col gap-4 text-sm text-[#64695F]">
                   <li><span class="text-[#7B884F]">01</span> Designing scalable backend systems</li>
                   <li><span class="text-[#7B884F]">02</span> Writing tests that build confidence</li>
                   <li><span class="text-[#7B884F]">03</span> Contributing to open-source projects</li>
               </ul>
           </div>
       </div>
   </div>
</Sec>

<Sec class=" bg-[#D7FA74] justify-between">
    <div>
        <h3 class="leading-normal font-mono font-normal text-sm text-[#3F4C29]">05 / LET’S BUILD SOMETHING</h3>
        <h1 class="leading-[1.2] font-sans font-medium text-3xl md:text-4xl lg:text-6xl my-5">Have a problem worth solving? <br class="hidden md:block lg:hidden"> Let’s talk.</h1>
    </div>
    <div class="flex flex-col gap-5 lg:mt-10">
        <h4 class="text-[#3F4C29] lg:text-lg">I’m looking for opportunities to learn, contribute, and build meaningful software with good people.</h4>
        <a href="mailto:jhonericssonytac365@gmail.com" class="inline-flex w-fit py-5 px-5 bg-[#20241E] text-[#F6F5EF] font-medium rounded-xl">
            jhonericssonytac365@gmail.com ↗
        </a>
    </div>
</Sec>

<Sec>
    <footer class="flex w-full flex-col gap-5 lg:flex-row lg:justify-between">
        <h1 class="text-[#64695F]">© 2026 jedy. Built with curiosity.</h1>
        <ul class="flex flex-row gap-5 font-medium">
            <li><a href="https://github.com/Jedybox" target="_blank" rel="noopener noreferrer">GitHub ↗</a></li>
            <li><a href="https://www.linkedin.com/in/jhon-ericsson-ytac-b097a12b9/" target="_blank" rel="noopener noreferrer">LinkedIn ↗</a></li>
            <li><a href="#top">Back to top ↑</a></li>
        </ul>
    </footer>
</Sec>
