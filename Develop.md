# Develop

> :information_source: This section refers to the React-based client and the Cypress tests. The Express-based server is deprecated.

Developing for Renku UI is easy! You will only need a recent version of [NPM](https://www.npmjs.com/) and [Git](https://git-scm.com/).

## Getting started

Once you clone the Renku UI repository locally, go into the `client` folder and install the dependencies with the `npm install` command. You can now start the [Vite](https://vite.dev/) server with the command `npm run start` and the interface will be available at the local URL [localhost:3000](http://localhost:3000).

The web interface requires some backend components, and there are two ways to have them:

* Create a full Renkulab deployment for development (re-using a public instance like [renkulab.io](https://renkulab.io/) isn't currently supported out-of-the-box).
* Mock the responses from the APIs.

The first approach is recommended since all the backend resources will be available, but it requires access to the SDSC Kubernetes infrastructure. This is available to all the official Renku team members and can be extended to other SDSC employees and collaborators.  Mind that deploying all the infrastructure separately is [technically feasible](https://renku.readthedocs.io/en/latest/how-to-guides/admin/deploying-renku.html) but overkill.

The second approach relies on the existing Cypress tests in the `tests` folder that mock many responses from the APIs. It's much quicker and has no additional requirements, but it might be tedious if you need to mock many new responses.

### Full deployment

If you have access to a full Renkulab dev deployment on the [SDSC Kubernetes infrastructure](https://rancher.iac.dev.renku.ch/), 
you can use [Telepresence](https://www.telepresence.io/) to swap the `renku-ui` pod with a local instance of the UI.

You need to install [NPM](https://www.npmjs.com/) to get the dependencies. Then you need [Telepresence](https://www.telepresence.io/), [Docker](https://www.docker.com/), and [Kubectl](https://kubernetes.io/docs/reference/kubectl/) to run a local instance of the UI and connect to the cluster.

The easiest way to get a deployment up and running is to use our CI automation on GitHub. Create a new PR with at least one commit and include a line with the text `/deploy` in the description. This will trigger the [acceptance-tests](https://github.com/SwissDataScienceCenter/renku-ui/blob/main/.github/workflows/acceptance-tests.yml) workflow that deploys a dev instance of Renkulab reachable at the URL `https://renku-ci-ui-<PR_number>.dev.renku.ch/`. The process takes a few minutes and Renku Bot will post the exact URL.

You can now run the [run-telepresence script](https://github.com/SwissDataScienceCenter/renku-ui/blob/main/client/run-telepresence.sh), provide the PR number, and access the instance from the URL you got from Renku Bot. Mind that it takes up to a minute for the new telpresence-injected pod to start serving pages; until that moment, the page you get won't come from your local code.

> :information_source: The CI workflow will update the deployment every time you commit and push to the same PR. This means the deployment will be updated within a few minutes with your latest additions and, as soon as you stop telepresence, an up-to-date UI pod will pick your latest changes.

> :warning: Telepresence might occasionally get stuck when the connection with your laptop is lost and the URL lead to a 50x page. The quickest fix requires running `telepresence uninstall --all-agents` and wait until a new pod comes online. You can then re-start telepresence.

### Mock responses

You can use the Cypress tests in the `tests` folder to mock API responses easily. There are no additional requirements.

See the [Cypress tests](#cypress-tests) section for further information.

