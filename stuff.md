

## Network
### VPN (GMU VPN on Linux without Cisco Secure Client)

You can use Linux's built-in NetworkManager VPN support with OpenConnect instead of installing Cisco Secure Client provided by GMU.

#### Install OpenConnect

> You likely already have all these packages installed if you are using KDE or GNOME.

- Debian / Ubuntu

    ```bash
    sudo apt update
    sudo apt install network-manager-openconnect network-manager-openconnect-gnome
    ```

- Fedora

    ```bash
    sudo dnf install NetworkManager-openconnect NetworkManager-openconnect-gnome
    ```

#### Configure the VPN

1. Open **Settings → Network → VPN → +**
2. Choose **Multi-protocol VPN client (OpenConnect)**
3. Set the gateway to:

    ```text
    vpn.gmu.edu
    ```
3. Select *General* (should automatically selected)

4. Connect and authenticate with your *GMU NetID* (e.g., tvn,  no @gmu.edu) and *Duo* (it will send you an authentication on Duo) as usual.

#### Optional: Connect from the terminal

- Debian / Ubuntu

    ```bash
    sudo apt install openconnect
    ```
- Fedora

    ```bash
    sudo dnf install openconnect
    ```
- Then connect with:  

    ```
    sudo openconnect --protocol=anyconnect https://vpn.gmu.edu/general
    ```

This lets you access the GMU VPN on Linux without installing Cisco Secure Client.

## Email: Setting up Thunderbird on Linux for GMU (Exchange/Office 365)

GMU email is hosted on Microsoft 365 / Exchange Online. Thunderbird can connect to it over IMAP/SMTP using Microsoft's OAuth2 ("Modern Auth") — no app password or special config needed once you know the right server settings.

1. **Add Account → Email** in Thunderbird, enter your name, `<netid>@gmu.edu`, and your NetID password.
2. Let Thunderbird's autoconfig try first. If it doesn't find the right settings automatically, choose **Configure manually** and use:

    | | Incoming (IMAP) | Outgoing (SMTP) |
    |---|---|---|
    | Server hostname | `outlook.office365.com` | `smtp-mail.outlook.com` |
    | Port | `993` | `587` |
    | Connection security | SSL/TLS | STARTTLS |
    | Authentication | OAuth2 | OAuth2 |
    | Username | `<netid>@gmu.edu` | `<netid>@gmu.edu` |

3. When you click **Done**, a browser/embedded window will pop up for Microsoft login — sign in with your GMU NetID + Duo like normal. This is the OAuth2 flow; you should not need to type your password directly into Thunderbird.
4. Give the account a friendly name (e.g. "GMU") under **Account Settings → Server Settings** so it's easy to tell apart from personal accounts.

Notes:
- If OAuth2 sign-in fails or loops, double check the account type is `imap` (not POP), and that you're not being blocked by GMU's conditional access (may require being on GMU VPN — see the [VPN section](#vpn-gmu-vpn-on-linux-without-cisco-secure-client) above — or a registered/compliant device, depending on current IT policy).
- If Thunderbird prompts for a plain password instead of doing the Microsoft OAuth2 popup, your account's auth method got set incorrectly — go to **Account Settings → Server Settings → Authentication method** and set it to **OAuth2** for both the IMAP and SMTP entries, then restart Thunderbird.
- This works the same on native Linux Thunderbird and the Flatpak build (`org.mozilla.thunderbird`).

## Health Insurance: check whether your Premium Reward is actually applied

COVA offers a **Premium Reward of $17/month per covered person** (employee + each dependent) for completing the wellness assessment (COVA HealthAware / COVA Care wellness program). It's easy to assume this is automatically applied — it's not always obvious from your pay stub whether it actually is.

How to check:

1. Find your plan's full monthly premium from the [DHRM employee premiums PDF](https://www.dhrm.virginia.gov/docs/default-source/benefitsdocuments/ohb/open-enrollment-2024/24-25-employee-premiums.pdf) for your plan tier (e.g., Employee, Employee+Child(ren), Employee+Family).
2. Pay stubs are biweekly, so multiply your per-pay-stub deduction by ~2.166 (26 pay periods / 12 months) to get your effective monthly premium. Avoid using a summer pay stub for this — summer deductions can be $0 or inconsistent depending on whether you have summer pay/a 12-month contract, so the math won't line up.
3. Compare: if your computed monthly amount matches the full published premium exactly, **no reward is being applied**. If it's lower by ~$17 per covered person, the reward is applied.
4. The wellness assessment is tied to your specific plan — if you switch plans (e.g., COVA HealthAware → COVA Care) or add dependents mid-year, a previously completed assessment may not carry over, and a newly completed one may take a while to be reflected in payroll.
5. If the reward doesn't show up when expected, follow up with HR/Benefits directly — it doesn't self-correct.
