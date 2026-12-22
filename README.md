# 16. Production Readiness, GitHub & Railway Deployment

Alongside all the world-building, gameplay, NPC, event, and minigame improvements, I want this project to become a properly deployed, publicly accessible production website.

The ultimate goal is to have a polished, stable, playable public URL that I can share with friends, recruiters, developers, and anyone else.

This is not just a local development project anymore. I want to prepare it for a real public launch.

## A. GitHub Repository Management

Use my existing GitHub repository and inspect its current state before making changes.

Requirements:
- Preserve the existing repository, commit history, and working branches.
- Review the current Git status before modifying anything.
- Never overwrite, discard, or reset my existing work without explicit approval.
- Commit meaningful, logically grouped changes.
- Use clear, professional commit messages.
- Push completed and verified changes to GitHub.
- Maintain a clean repository structure.
- Update the README with the project's features, architecture, setup instructions, controls, and deployment information.
- Add or improve documentation where necessary.
- Ensure unnecessary files, build outputs, secrets, local credentials, and large temporary assets are excluded.
- Review the GitHub repository for deployment readiness.

If appropriate, configure GitHub Actions for automated build checks, testing, and deployment workflows.

## B. Railway Production Deployment

I want the game deployed through Railway so that it has a public URL accessible to anyone.

Inspect the existing application and determine the correct deployment architecture.

Evaluate:
- Whether the Three.js frontend should be deployed as a static site or through a production web server.
- Whether the existing project requires a persistent backend.
- Whether any backend services, APIs, databases, or server-side systems are necessary.
- Whether the current asset structure and loading system are compatible with production deployment.
- Whether large 3D assets, textures, models, audio, and other files need special handling or optimization.

Do not introduce unnecessary backend infrastructure just for the sake of having a backend.

If a backend is necessary, use the existing architecture where possible and implement a reliable, maintainable production solution.

If the frontend can be deployed independently, deploy it properly and explain the architecture.

## C. Production Build & Reliability

Prepare the project for production.

- Verify that the application builds successfully.
- Fix production-only issues.
- Check asset paths and loading behavior.
- Ensure routing works correctly.
- Check environment variables and configuration.
- Ensure the application does not depend on my local filesystem or development environment.
- Verify that all required assets are available to public visitors.
- Check for broken links, missing files, failed requests, and console errors.
- Ensure Rive integrations and other external services work correctly in production where applicable.
- Verify the game can load and run from the deployed public URL.
- Test the production build independently of the development server.

Do not assume a successful local development build guarantees a successful production deployment.

## D. Public URL & Launch

Deploy the finished application to Railway.

Requirements:
- Configure the correct Railway project and service.
- Use the correct build and start commands.
- Configure required environment variables securely.
- Ensure the service binds to the appropriate host and Railway-provided port.
- Configure the public domain.
- Verify that the website is reachable externally.
- Confirm the game actually loads and is playable through the public URL.
- Test a fresh browser session rather than relying on cached local assets.
- Confirm the application remains available after deployment and can recover from a restart.

I want a public link that I can share directly.

If Railway offers a generated public domain, use it initially. A custom domain can be configured later if needed.

## E. Security & Production Configuration

Review the application for production security risks.

- Never commit API keys, access tokens, passwords, credentials, or private configuration.
- Use Railway environment variables for server-side secrets.
- Keep public frontend configuration separate from private backend secrets.
- Ensure private credentials cannot be exposed through frontend bundles.
- Review dependencies and obvious security issues.
- Avoid exposing unnecessary debug information.
- Configure appropriate error handling and production logging.
- Do not introduce unnecessary authentication or account systems unless the project requires them.

## F. Performance & Public Accessibility

The game must be usable by people who do not have my hardware or development environment.

Evaluate:
- Initial loading time.
- 3D model and texture sizes.
- Audio loading.
- Asset loading strategy.
- Frame rate and memory consumption.
- Browser compatibility.
- Graphics settings.
- Loading screen and progress feedback.
- Failure recovery when assets cannot load.
- Low-end hardware performance.
- Mobile compatibility if the current control system supports it.

Do not sacrifice the existing visual quality unnecessarily. Improve performance through appropriate asset optimization, loading strategies, LOD, instancing, and other suitable techniques.

The public website should feel polished and intentional, not like a development preview.

## G. Deployment Workflow

Establish a reliable workflow:

1. Implement and test features locally.
2. Verify existing functionality and regression tests.
3. Build the production version.
4. Review the changes.
5. Commit and push the verified changes to GitHub.
6. Deploy to Railway.
7. Verify the actual public deployment.
8. Investigate and resolve deployment failures.
9. Report the final deployment status and public URL.

Where appropriate, automate future deployments from GitHub.

Do not claim the application is deployed until the public URL has actually been tested.

## H. Skills & Tool Usage

Use the skills, agents, tools, and project capabilities available to you where they genuinely improve the result.

Inspect the installed skill list and determine which skills are relevant.

Prioritize relevant capabilities such as:
- Three.js development and 3D optimization.
- Frontend design and visual quality.
- UI/UX Pro Max.
- Frontend Design.
- Superpowers for structured engineering workflows.
- Existing project-specific skills.
- Testing and QA tools.
- Browser-based visual inspection.
- GitHub repository management.
- Railway deployment and production debugging.
- Rive integration and animation workflows.

Use skills intelligently rather than invoking every installed skill indiscriminately.

Read the relevant skill instructions before using them.

Prefer focused investigations and implementation over repetitive planning or unnecessary tool calls.

Use subagents where they provide genuine value, such as parallel QA, asset inspection, production architecture review, or independent code review.

Do not make unsupported assumptions about Railway, GitHub, Rive, or any external service. Inspect the actual project configuration and use available documentation and tools.

## I. Final Production Deliverable

At completion, I expect:

1. The expanded and improved playable game.
2. The completed world events, NPC improvements, buildings, and minigames that have been implemented.
3. A clean, updated GitHub repository.
4. A successful production build.
5. A successful Railway deployment.
6. A working public URL.
7. Updated project documentation.
8. A concise technical report covering architecture, deployment, testing, and remaining limitations.

If you encounter a step requiring my account authentication, service selection, workspace approval, billing confirmation, or other explicit user action, stop at that specific step and tell me exactly what to do.

## J. Collaboration & Questions

I want the best possible outcome, not rushed or superficial implementation.

Before making major architectural or gameplay decisions:
- Inspect the existing implementation.
- Identify genuinely missing information.
- Ask me focused questions when my creative vision, gameplay mechanics, hosting requirements, or account configuration is unclear.
- Group related questions together when practical.
- Offer sensible recommendations when I am unsure.
- Clearly distinguish essential questions from optional suggestions.

Do not ask me to make technical decisions that you can reliably determine by inspecting the project.

Once the necessary decisions are clear, proceed autonomously with implementation, testing, and deployment.

The goal is to build an excellent game and turn it into a stable, publicly accessible production experience.
