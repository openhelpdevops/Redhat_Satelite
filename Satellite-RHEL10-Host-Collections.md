# Red Hat Satellite | RHEL 10 DEV registration and Host Collections

## 1. When to use these commands

Run the Hammer commands on **satellite.kubinfra.com**. Copy one block at a time. This example assumes that you have published CCV_RHEL10 version 1.0 and created DEV and Warsaw-Lab.

**Already registered?** Your host list shows ipa.kubinfra.com using dev/ccv_rhel10. Start with the checks in steps 3.2 and 3.9. Skip existing objects and leave the IPA registration in place. The host list alone does not confirm collection membership.

## 2. What is the purpose of Host Collection?

A Host Collection is a named group of servers you can select together in Satellite. Imagine you have 100 servers and want to patch the 20 DEV servers first. Select **HC_CCV_RHEL10_DEV**, review its members, and schedule the update for those machines. TEST and PROD can wait for their own maintenance windows.

```mermaid
flowchart TD
    S["Satellite · KUBINFRA"] --> C["CCV_RHEL10"]
    C --> D["DEV"]
    C --> T["TEST"]
    C --> P["PROD"]
    D -->|DEV key assigns| DH["HC_CCV_RHEL10_DEV"]
    T -->|TEST key assigns| TH["HC_CCV_RHEL10_TEST"]
    P -->|PROD key assigns| PH["HC_CCV_RHEL10_PROD"]
    DH --> A["20 servers"]
    TH --> B["30 servers"]
    PH --> F["50 servers"]
    style S fill:#93c5fd,color:#111827
    style C fill:#d8b4fe,color:#111827
    style D fill:#86efac,color:#111827
    style T fill:#fde68a,color:#111827
    style P fill:#fca5a5,color:#111827
    style DH fill:#bbf7d0,color:#111827
    style TH fill:#fef3c7,color:#111827
    style PH fill:#fecaca,color:#111827
    style A fill:#dcfce7,color:#111827
    style B fill:#fef9c3,color:#111827
    style F fill:#fee2e2,color:#111827
```

The counts are examples. The commands below configure only DEV. Each branch assumes someone linked its activation key to the matching collection. Matching names alone do nothing.

| Question | Satellite setting |
|---|---|
| Which packages can this host access? | The version of CCV_RHEL10 promoted to DEV and the enabled repositories |
| Which servers should receive this job? | The members of the selected Host Collection |
| How does a new server get both settings? | Register it with AK_CCV_RHEL10_DEV after completing step 3.5 |

A collection is optional. We use it so that each new DEV server joins the patching group during registration. Joining the collection does not install updates.

## 3. Commands explained

### 3.1 Promote the approved composite version to DEV

Use 1.0 only for the initial release if that is the approved version. Promotion makes its packages available to DEV hosts. Installing updates is a separate action.

```bash
hammer content-view version promote --organization "KUBINFRA" \
  --content-view "CCV_RHEL10" --version "1.0" --to-lifecycle-environment "DEV"
```

### 3.2 Verify the content view environment

Look for dev/ccv_rhel10. The first label identifies the lifecycle environment and the second identifies the composite content view. Use this pair in step 3.3.

```bash
hammer content-view-environment list --organization "KUBINFRA"
```

### 3.3 Create the DEV activation key once

New hosts using this key receive dev/ccv_rhel10. The unlimited-hosts option removes the registration count limit on this key.

```bash
hammer activation-key create --organization "KUBINFRA" --name "AK_CCV_RHEL10_DEV" \
  --unlimited-hosts --content-view-environments "dev/ccv_rhel10"
```

### 3.4 Create the optional DEV Host Collection once

This creates an empty group with no membership limit. You can skip steps 3.4 and 3.5 if you manage hosts individually.

```bash
hammer host-collection create --organization "KUBINFRA" \
  --name "HC_CCV_RHEL10_DEV" --unlimited-hosts
```

### 3.5 Link the activation key to the collection

New hosts registered with this key automatically join the DEV collection. For an existing host such as ipa.kubinfra.com, check membership separately under **Hosts → Host Collections → HC_CCV_RHEL10_DEV → Hosts**. Add it there if needed.

```bash
hammer activation-key add-host-collection --organization "KUBINFRA" \
  --name "AK_CCV_RHEL10_DEV" --host-collection "HC_CCV_RHEL10_DEV"
```

### 3.6 Enable BaseOS

BaseOS supplies core operating system packages. In steps 3.6–3.8, value 1 explicitly enables a repository for new registrations. Skip an override if the default already enables the repository. The repository must be available in the promoted content.

```bash
hammer activation-key content-override --organization "KUBINFRA" --name "AK_CCV_RHEL10_DEV" \
  --content-label "rhel-10-for-x86_64-baseos-rpms" --value 1
```

### 3.7 Enable AppStream

AppStream supplies applications, language runtimes and additional packages.

```bash
hammer activation-key content-override --organization "KUBINFRA" --name "AK_CCV_RHEL10_DEV" \
  --content-label "rhel-10-for-x86_64-appstream-rpms" --value 1
```

### 3.8 Enable Satellite Client

This makes Satellite client tools available for installation. Enabling the repository alone installs no packages.

```bash
hammer activation-key content-override --organization "KUBINFRA" --name "AK_CCV_RHEL10_DEV" \
  --content-label "satellite-client-6-for-rhel-10-x86_64-rpms" --value 1
```

### 3.9 Check the activation key

Review the content view environment and linked collection before registering a new host. Changes to the key apply to future registrations.

```bash
hammer activation-key info --organization "KUBINFRA" --name "AK_CCV_RHEL10_DEV"
```

### 3.10 Generate a registration command for a new client

Run this block on Satellite. It prints a curl command. Run that generated command as root on the intended **new RHEL 10 client** within one hour. Keep the token private. The client must trust the Satellite certificate authority.

```bash
hammer host-registration generate-command --organization "KUBINFRA" --location "Warsaw-Lab" \
  --activation-keys "AK_CCV_RHEL10_DEV" --setup-remote-execution true \
  --setup-insights false --update-packages false --jwt-expiration 1 --insecure false
```

| Option | Effect |
|---|---|
| --location | Assigns the host to Warsaw-Lab |
| --activation-keys | Applies the DEV registration settings |
| --setup-remote-execution true | Requests setup for running remote jobs |
| --setup-insights false | Skips Insights setup |
| --update-packages false | Skips a package upgrade during registration |
| --jwt-expiration 1 | Gives the registration token a one-hour lifetime |
| --insecure false | Keeps certificate verification enabled |

## 4. Verify before patching

On Satellite, check the host assignment and the version in DEV.

```bash
hammer host list --organization "KUBINFRA"
hammer content-view version list --organization "KUBINFRA" --content-view "CCV_RHEL10"
```

On the registered client, check enabled repositories and available updates.

```bash
dnf repolist --enabled
dnf check-update
```

For the next patch cycle, sync the repositories, publish the component view, update the pinned component version in the composite, publish the composite and promote the approved version to DEV. Review collection members before scheduling the patch job. Reuse the key and collection.

[Red Hat activation key documentation](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/managing_content/managing_activation_keys_content-management)

