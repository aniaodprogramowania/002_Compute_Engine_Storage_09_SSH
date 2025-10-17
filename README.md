<p align="center">
  Google Cloud Platform — Metadata-Managed SSH Keys (Project-Level)
</p>

> **Goal:** Understand how SSH access works in Google Cloud, focusing on **metadata-managed SSH connections at the project level**.  
> This mechanism allows you to temporarily grant access to VM instances **without manually managing SSH keys**.

---

## Step-01: Introduction

In Google Cloud, you can connect to virtual machines (VMs) via SSH in different ways. Understanding these is **important for the GACE exam**.

### SSH Connection Management Types

| Type | Description |
|------|--------------|
| **Metadata-Managed (Project/Instance Level)** | SSH keys are stored in project or instance metadata. The browser or gcloud command generates temporary keys automatically. |
| **OS Login (Recommended)** | SSH access managed through IAM roles and user accounts — more secure and auditable. |
| **Manually Managed Keys** | You create and upload SSH keys yourself to project or instance metadata. |

### In this guide  
We will focus on **Automatically Configured Metadata-Managed SSH Connections** at the **Project Level** — the default method when you connect via the **Google Cloud Console or Cloud Shell**.

---

## Step-02: Create a VM Instance

Let’s create a simple VM to practice SSH access.

```
# Set your project
gcloud config set project ania-levelup

# Create a VM instance
gcloud compute instances create vm1 \
  --zone=us-central1-a \
  --machine-type=e2-micro \
  --network-interface=subnet=default \
  --tags=http-server \
  --metadata-from-file=startup-script=wgrywka.sh
```

Step-03: Connect to VM Instance using “Open in Browser Window”

Follow these steps carefully to connect to your virtual machine (VM) using the Google Cloud Console.

---

### Step-by-Step Instructions

1. Go to **Compute Engine → VM Instances → vm1**
2. Click **SSH → Open in Browser Window**
3. Once connected, in another browser tab, go to  
   **Compute Engine → Settings → Metadata → SSH Keys**

You’ll now see the SSH key automatically added by Google Cloud.

Why do we already see an SSH key here?

You can see the **same SSH key** in the metadata because **you’ve already connected to this VM before using the same Google account**.

When you first clicked **“Open in Browser Window”**, Google Cloud automatically:
1. Generated a temporary SSH key pair (public/private)
2. Uploaded your **public key** to the **project metadata**
3. Used it to log you in as your **Google account username** (for example: `ania@gmail.com` → username `ania`)

Now, when you open **Compute Engine → Settings → Metadata → SSH Keys**,  
you’ll see the **same key** still listed — because it was created for **this same user** during your previous connection.

---

**In short:**  
You see the same SSH key because you are connecting again **as the same user**.  
Google Cloud recognizes your account and reuses or refreshes the key automatically during each new SSH session.


---

### What Happens Behind the Scenes?

When you click **“Open in Browser Window”** for the **first time**, Google Cloud does all the setup automatically to allow you to connect securely to your VM.

---

#### The first time you connect:

1. **Google Cloud generates** a **new temporary SSH key pair** (a public and a private key).  
2. The **public key** is automatically **uploaded to your project metadata**.  
3. The **private key** is kept **only inside your browser session** — Google **never stores it**.  
4. The key is **valid for about 5 minutes** and then it **expires automatically**.  
5. **Compute Engine (GCE)** retrieves your public key from metadata,  
   creates a **Linux user account** on the VM (based on your Google username),  
   and places the key into the authorized keys file:
   ```
   ~/.ssh/authorized_keys
   ```
6. After this setup, you are logged in to the VM using a secure SSH session.

#### When you connect again (next time):

1. Google Cloud recognizes your account and may reuse or refresh your key automatically.
2. You’ll see the same SSH key (or a new temporary one for the same user) listed under Compute Engine → Settings → Metadata → SSH Keys.
3. The connection is quicker, because the user and SSH configuration already exist on the VM.

---

### In Summary

- The **first time** you connect, Google Cloud sets up everything **from scratch**:
  - Generates a **temporary SSH key pair** (public & private)
  - Uploads the **public key** to **project metadata**
  - Creates a **Linux user account** on the VM based on your Google username
  - Adds your public key to:
    ```bash
    ~/.ssh/authorized_keys
    ```

- The **next time** you connect:
  - Google Cloud **recognizes your account**
  - Reuses or refreshes your SSH key automatically
  - Lets you connect **seamlessly as the same user** without extra setup

---

**Quick takeaway:**  
Google Cloud makes the first SSH connection slower (because it has to configure everything),  
but all future connections are much faster — since your user and SSH key are already in place.

---

### Important Notes (Must-Know)

#### NOTE 1 — Privacy
Google **never** has access to your private SSH key.  
The private key is stored **only in your browser session** and is not transmitted or saved by Google Cloud.

---

#### NOTE 2 — Connection Limitations
You can establish a connection to your VM **only** using one of the following methods:

- **Google Cloud Console (Browser SSH)**
- **`gcloud compute ssh`** command

Third-party SSH clients such as **PuTTY**, **Termius**, or **MobaXterm** will **not work**.  
This is because the private SSH key is **temporary** and exists **only for the duration of your browser session**.  
After your session ends or the key expires, it cannot be reused for external tools.

---

#### NOTE 3 — Performance
The SSH connection process may take slightly longer because Google Cloud must perform several setup steps at runtime:

1. Generate a temporary SSH key pair  
2. Upload the public key to project metadata  
3. Create a corresponding Linux user on the VM  
4. Validate and authorize the connection

Due to this overhead, metadata-managed SSH is **less efficient for large-scale or production environments** where multiple or persistent SSH sessions are required.  
In such cases, **OS Login** or a **centralized key management approach** is recommended.

---

## Step-04: Create a New Linux Username (Metadata-Managed SSH)

You can change your Linux username directly within the browser-based SSH session.

---

### Procedure

1. Navigate to **Compute Engine → VM Instances → vm1**.  
2. Click **SSH → Open in Browser Window** to open an SSH session in your browser.  
3. In the SSH browser window, select **Settings → Change Linux Username**.  
4. Enter a new username (for example: `aniadev`) and click **Change**.

---

### Observation

### Observation

- The **existing SSH key pair** is reused for the new Linux username.  
- The **same public key** remains in **project metadata** under your Google Cloud account.  
- You are automatically **reconnected** to the VM using the new username,  
  but the SSH key entry in metadata does **not** change.  

You can verify this by checking:  
**Compute Engine → Settings → Metadata → SSH Keys**  
— the key will look the same as before, because it is tied to your Google account identity, not the Linux username.

---

### Additional Note

Each Linux username on a VM has its own corresponding SSH key entry in metadata.  
When you change the username, Google Cloud creates a new SSH configuration specific to that identity.  
This ensures isolation between users and allows multiple team members to connect securely using their own credentials.

---

## Step-05: SSH Connect to Linux VM Using gcloud CLI

You can connect to your VM instance either from the **Google Cloud Shell** in the Console  
or from your **local terminal** (if you have the Google Cloud SDK installed).

---

### Option 1 — Using Google Cloud Shell (Recommended for Beginners)

1. In the Google Cloud Console, click the **Cloud Shell** icon (terminal symbol) in the top navigation bar.  
2. Wait for the Cloud Shell environment to initialize.  
   You’ll see a terminal prompt like:
   ```
   your-user@cloudshell:~$
   ```
3. (Optional) Navigate to your working directory:
   ```
   cd .ssh
   ```
4. Verify Authorized SSH Keys on the VM
   Once connected to your VM via SSH, you can list the public SSH keys authorized for your user account by running
   
  ```
  cat ~/.ssh/authorized_keys
  ```
  This file contains the public SSH keys that are allowed to connect to this Linux user account on the VM.

  Each line represents a single public key, which can belong to:

  - A Google Cloud user who connected through the Console or gcloud CLI
  - A manually added key (if configured)

---

### Why It’s Useful

- Confirms that your temporary metadata-managed SSH key has been correctly added.
- Helps you verify who has access to the VM at the operating system level.
- Useful for troubleshooting SSH login issues or validating key propagation.

## Step-06: Key GACE Exam Theory

| **Concept** | **Description** |
|--------------|-----------------|
| **Metadata-managed SSH** | SSH keys are stored in project or instance metadata. Used by default when connecting through the GCP Console or `gcloud`. |
| **Project-level metadata** | Applies to **all instances** in the project. Keys stored here can access any VM unless restricted. |
| **Instance-level metadata** | Applies only to a **specific VM**. Overrides project-level metadata for that instance. |
| **OS Login** | Google-recommended method that maps IAM users to Linux accounts for more secure and auditable SSH access. |
| **Expiration of keys** | Temporary SSH keys (generated by the browser or `gcloud`) **expire after 5 minutes**. |
| **Private key handling** | Private keys **never leave your environment** and are **not stored by Google**. |
