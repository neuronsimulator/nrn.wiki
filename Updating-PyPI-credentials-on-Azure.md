## Overview

The NEURON project's location on Azure is: https://dev.azure.com/neuronsimulator/nrn/.
We currently use Azure in two scenarios:

- building wheels on x86_64 for MacOS and Linux as part of CI (activated on PRs)
- building and uploading wheels on -||- as part of a schedule

The latter is achieved using twine, through [this CI file](https://github.com/neuronsimulator/nrn/blob/b94c5c36c0a97937cbde2eb0f8de521c4310d11f/ci/azure-wheel-test-upload.yml).

Twine uses a username and a password to upload the wheels to PyPI. Occasionally, one needs to update the PyPI credentials, which is what this page explains.

## Procedure

For security reasons, for uploading to PyPI one must generate an access token. To do this, go to [this link](https://pypi.org/manage/account/) (should also be reachable by clicking on your username on PyPI and going to "Account settings"), then scroll to the "API tokens" section, which should look like this:

<img width="857" alt="api_token_screen" src="https://github.com/user-attachments/assets/751e5f53-90d6-4eb5-b6f5-257a54403414" />

Click on "Add API token", and fill in the information as below (you can change the token name):

<img width="857" alt="Screenshot 2025-05-16 at 13 17 00" src="https://github.com/user-attachments/assets/111d7004-e634-4b7f-b952-c3dcce68f707" />

Afterwards, click on "Copy token" below:

<img width="857" alt="api_token_generated" src="https://github.com/user-attachments/assets/679db259-8cc7-4f6d-aad2-1632eeb88ba2" />

Then go to Azure, and go to project settings of NEURON (https://dev.azure.com/neuronsimulator/nrn/_settings/), and click on "Service connections" under "Pipelines", and click on "AzureNeuronPypiNightly" (see picture below):

<img width="619" alt="azure_screen" src="https://github.com/user-attachments/assets/c0bd8667-819c-41df-ab0a-bf126152a269" />

Finally, click on the "Edit" button in the top-right part of the screen:

<img width="1145" alt="azure_screen2" src="https://github.com/user-attachments/assets/4a31683c-e57c-44b3-b223-5f665dcd472e" />

Finally paste the token you copied earlier in the "Password" field:

<img width="453" alt="azure_screen3" src="https://github.com/user-attachments/assets/11b576d3-e13e-49fa-84fd-48a1257a9c29" />

and scroll down to click "Save".

From that point onward, the Azure CI will use the new credentials for uploading nightly releases to PyPI.