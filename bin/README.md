# Confluence CLI — Installation Guide

## 1. Install the Executable

Copy `confluence.exe` into a folder that is already in your Windows `PATH`
(user or system), **or** add this `bin` folder to your user `PATH`:

1. Open **Settings > System > About > Advanced system settings**
2. Click **Environment Variables**
3. Under **User variables**, select `Path` and click **Edit**
4. Click **New** and paste the full path to this `bin` folder
5. Click **OK** to save

Verify the installation by opening a new terminal and running:

```bash
confluence --help
```

---

## 2. Locate the Configuration Home

Run the following command:

```bash
confluence config
```

This displays the path where the CLI expects its configuration files
(referred to as **Config Home** below).

---

## 3. Copy the Configuration Files

Copy every file from the `config` folder of this repository into the
**Config Home** shown in the previous step:

- `confluence.yaml`
- `diagrams.yaml`
- `.env`

---

## 4. Set Your Personal Credentials

Open the `.env` file you just copied and fill in your own values:

```text
CONFLUENCE_USER_NAME=your.email@mousquetaires.com
CONFLUENCE_API_KEY=your_api_key_here
```

### How to Generate an Atlassian API Token

1. Go to <https://id.atlassian.com/manage-profile/security/api-tokens>
2. Click **Create API token**
3. Give it a label (e.g. *confluence-cli*) and click **Create**
4. Copy the generated token — it is only shown once
5. Paste it as the `CONFLUENCE_API_KEY` value in your `.env` file

!!! warning "Keep Your Token Secret"
    Never commit your `.env` file to version control. The API token grants
    access to Confluence with your account privileges.
