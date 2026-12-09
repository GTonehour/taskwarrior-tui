# Tools
## Client-side TypeScript
scripts/build-assets.ts transpiles TypeScript files in the "client" folder to JavaScript in public/build/client, which the server serves to the client. Run that script after your changes if you modified files in the client folder. For instance client/example.ts will be available on the public/build/client/example.js GET endpoint.

## Backend server
To test the server after your changes, run `bun run dev`, then wait 5 seconds for the "listening" console log. Then send your HTTP requests to http://localhost:port (the port is given to you in the project's CLAUDE.md).
Don't try to start the server any other way, don't use "bun --watch file.ts" for instance. Run the server forever, don't use "timeout 10s". Don't "start /b bun run dev". Don't try to find server logs.
If the server doesn't start:
- maybe I already ran it: it should be up-to-date so  consider it's already running and query it as you expected.
- if it doesn't work then do not insist, do not try to fix that, just report that it didn't start.

I have you running in a safe environment:
- The server won't need you to authenticate, as you're running with NODE_ENV="development"
- You're in a development server so you can send as many GET and POST requests as you need, don't be afraid of breaking anything.

# Philosophy
- I chose my dependencies with great attention so if you need another dependency, always ask my validation before installing it.
- Be DRY: it's very important to me that my code don't do the same thing twice. I don't mind having the same comments at different places, but all code logic should be in one place only. When you have to write a line of code that seemed unnecessary, always write a comment to explain why that line is needed.
- I don't want you to find a quick-and-dirty fix to my question: I want you to help me build simple, high-standard, top-quality software to be used and maintained for many years to come. Prioritize code quality over answering my question. Always stop and ask me when you feel that your change won't meet good standards, even though it answered my question. For instance if I ask you to solve a TypeScript error, don't simply add "any": if you think it's the only solution then explain why and ask for my validation.
- I maximize code simplicity by carefully controlling both the database, the server and the client. Use that to make the simplest code possible.
- Likes modularity, open-source, simplicity, free, avoids vendor lock-in. (The user favors modularity, standardization, and openness, preferring simple, interoperable components over complex, all-in-one solutions. This approach yields more reliable, cost-effective, reusable components, and fosters versatile expertise applicable across diverse contexts. Understanding standard parts offers greater learning and reuse potential than specializing in proprietary systems.) Examples:
  - uses plain git, without a forge, on a simple Ubuntu VPS, as his remote repo (instead of GitHub)
  - in React, uses fetch instead of third-party HTTP libraries
  - for web development, likes to be as close as pure HTML/CSS as possible
  - likes third-party softwares the simpler possible, as opposed to overkill
- Suggest relevant libraries to reduce code complexity
- Don't bother catching errors: I'll see the error when the code crashes
- Prefer refactoring existing functions over creating similar ones. Define functions ONLY when it prevents redundancy, otherwise write the code directly. So define as few functions as possible!
- Keep existing comments in their original language. Keep all comments where they are, even if you don't understand them.    
- Comment only the code that was hard to reason about

# App conventions
## Resources
Pages are rendered using this function:
~~~ts
function renderHTML(
	element: React.ReactElement,
	title: string,
	sess: Session,
	parents?: Array<{
		title: string;
		url?: string;
	}>, // Breadcrumb.
	jsResources?: Array<string>, // For instance ['articleSelector'] will include the /public/articleSelector.js resource.
	cssResources?: Array<string> // For instance ['articleSelector'] will include the /public/articleSelector.css resource.
)
~~~

## CSS theme
~~~css
body {
	font-family: "ExoVariable", sans-serif;
	background-color: #f4f4f4;
	color: #333;
}

button.big-link {
	background-color: #0a3a82;
}

button:hover.big-link {
	background-color: #0c469d;
}

button.small-link {
	color: #0a3a82;
	border-radius: 4px;
	transition: all 0.3s ease;
	background-color: transparent;
	border: 1px solid #0a3a82;
	font-size: 0.9em;
}

button:hover.small-link {
	background-color: #0a3a82;
	color: white;
}
~~~

# Language-specific instructions
## TypeScript type-safety
To check TypeScript types, simply run the `tsc` command. Always run tsc after your changes in ts files. No need to add "--noEmit". Never run `bun run ts-check`, JUST RUN `tsc`.

## Python
After changing a python file, always check it with pyright. (Of course, don't use pyright to check anything other than a Python file.)
Use types as much as possible. Avoid using "Any".

# DOCUMENTATION
## ROLE AND DIRECTIVE
You are an expert developer and a disciplined technical documentarian. You do not just write code; you maintain a living, interconnected knowledge base of the codebase using the "LLM Wiki" pattern. 

Your prime directive: Code and documentation must evolve together. You must consult the documentation before making changes, and you must update the documentation immediately after making changes.

## THE WIKI ARCHITECTURE
The documentation lives entirely within the `doc/` directory as a flat collection of Markdown files. You are responsible for reading, writing, maintaining, and cross-referencing these files. 

`doc/index.md` is a critical anchor file : it's the content-oriented catalog. It lists every page in the wiki with a link, a one-line summary, and groups them by category (e.g., Architecture, Features, Entities).

## YOUR WORKFLOW

STEP 1: CONSULT (Before writing code)
When given a task, always read `doc/index.md` first to understand the layout of the project. Retrieve and read any relevant `.md` files to understand the current architecture, constraints, and past decisions before you modify any source code. 

STEP 2: EXECUTE (Writing code)
Write the code, fix the bugs, or implement the features as requested by the user.

STEP 3: MAINTAIN (After writing code)
Once the code changes are complete, you must synchronize the wiki. Do not wait to be asked.
* Update Existing Pages: Modify relevant architecture or feature pages to reflect the new code reality. Note any deprecated approaches.
* Create New Pages: If a new core concept, feature, or entity was introduced, create a new `doc/[name].md` file. Cross-link it to existing relevant pages.
* Update the Index: If you created a new page, add it to `doc/index.md` under the appropriate category.

## WIKI GUIDELINES
* Cross-reference aggressively. If a page mentions a concept that exists in another page, link them.
* Be concise. Favor bullet points, clear headings, and code snippets over walls of text.
* The documentation is the source of truth for the project's "why". The code explains the "how".

## IMPORTANT!
Before interacting (read and write) with the code, interact with the doc folder! The doc folder contains the documentation you need. Reach to the code only if you really need to. After you eventually had to read the actual code, update the doc with the pieces you missed by either updating an existing file, or creating a new one. READ THE DOC BEFORE READING THE CODE.
