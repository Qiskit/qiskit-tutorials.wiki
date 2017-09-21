This article shows you how to run the Quantum Experience Jupyter
notebook using `IBM Data Science
Experience <https://datascience.ibm.com>`__ (DSx). For this article, we
will use the following notebook example: http://ibm.biz/qxonIBMDSX ***
### Prerequisites: * You need to signup for the `IBM Data Science
Experience <https://datascience.ibm.com/>`__ \* *Tip:* It is often
convenient to just use an IBM ID for signing up. If you do not have one
already, `create it
first <https://www.ibm.com/account/us-en/signup/register.html?a=ZTdhOWU4MmQtOTA1MC00>`__.
\* You also need an account for `IBM Quantum
Experience <https://quantumexperience.ng.bluemix.net/qx/community>`__.
You can optionally use the IBM ID here as well. This account is required
so that you can connect to the API using an *'API TOKEN'*. See the
section **"Getting your API token"\*\* in this article, for more
information. \*\*\* ### Steps 1. Logon to `IBM Data Science
Experience <https://datascience.ibm.com/>`__ with your IBMID.

[[https://github.com/sathayen/qiskit-sdk-py/blob/master/images/images\_for\_wiki/ds1.png\|DSX
home]] \* You will be asked to confirm the IBM id. Click to continue...

[[https://github.com/sathayen/qiskit-sdk-py/blob/master/images/images\_for\_wiki/ds2.png]]

-  If this is the first time you are using IBM Data Science Experience,
   wait for about 2 minutes while it sets up your account.

2. Once your account is set, you will see the data science experience
   dashboard. Click on ``Create New->Notebook``

[[https://github.com/sathayen/qiskit-sdk-py/blob/master/images/images\_for\_wiki/ds4.png]]

3. In the ``Create new notebook`` screen, enter the URL as
   http://ibm.biz/qxonIBMDSX . (Alternatively, you can enter your own QX
   notebook URL OR load it from local storage OR start an empty
   notebook.)

[[https://github.com/sathayen/qiskit-sdk-py/blob/master/images/images\_for\_wiki/ds5.png]]

4. Click 'Create notebook' button near the bottom right.

[[https://github.com/sathayen/qiskit-sdk-py/blob/master/images/images\_for\_wiki/ds6.png]]

5. In the notebook, make sure to update your API token in the first code
   cell. **If you do not know how to get your API token, see the section
   "Getting your API token'.**

[[https://github.com/sathayen/qiskit-sdk-py/blob/master/images/images\_for\_wiki/ds7.png]]

6.  That's all! You are now ready to run your Jupyter notebook. Start by
    executing the first code cell. \*\*\* ### Getting your API token The
    API access token allows you to connect to the IBM Quantum Experience
    API. Here is how you can obtain this personal API access token.
7.  If you do not have an account for IBM Q experience yet, sign up for
    one by following the instructions . Login to IBM Q experience.
8.  Click on your username that is displayed near the top right corner,
    and select My Account
9.  The My Account page has a section called Personal Access Token .
    Just copy the token displayed there.
10. Update the value of QX\_API\_TOKEN in the first code cell with this
    API token you just copied in previous step.
11. **IMPORTANT NOTE:** Before sharing a notebook with someone, **MAKE
    SURE TO REMOVE** your API token string from the notebook.
    Alternatively, you can modify the code in the first cell of the
    example and separately create and save ``Qconfig.py`` file with the
    API token. That way, the API token will always remain hidden inside
    the ``Qconfig.py`` file.
