# RHEL 10 patching with Red Hat Satellite

**KUBINFRA • x86_64 • Warsaw-Lab**

## 1. Choose the correct workflow

**Satellite UI**

Select **KUBINFRA** and the applicable location in the top navigation. Check **Administer → About** or the About page for your Satellite release. Menu wording can vary. Choose either Hammer or the UI for each operation. Refresh and verify before continuing.

**Procedure and commands**

- **Existing hosts** — Check the assigned Content View in step 8 first. Use step 15 for direct CV hosts or step 16 for composite hosts.
- **New deployment** — Follow steps 2–10. For composite hosts use 10A then 14. For direct hosts use 11–14. Skip creation of existing objects. Patch and test a pilot host before promoting to the next environment.
- **Where to run commands** — Run Hammer on Satellite with an authorized account. Run registration, DNF and system checks as root on the RHEL 10 client. Run each command separately and resolve failures before continuing.

| Repository | Set ID for enablement | Repository ID for sync |
|---|---:|---:|
| BaseOS RPMs | 21542 | 40 |
| AppStream RPMs | 21548 | 41 |
| Satellite Client 6 RPMs | 23147 | 42 |

These IDs came from your KUBINFRA output. All three repositories were enabled. Verify IDs again if you rebuild Satellite.

```mermaid
flowchart TD
 A["Red Hat CDN"] -->|Sync| B["Satellite Library"]
 B -->|Publish| C["CV_RHEL10"]
 C -->|Direct assignment| D["DEV pilot"]
 C -->|If included| E["Publish CCV_RHEL10"]
 E --> D
 D -->|Patch and validate| F["TEST"]
 F -->|Approve same version| G["PROD batches"]
 style B fill:#bfdbfe,color:#111827
 style D fill:#bbf7d0,color:#111827
 style F fill:#fef08a,color:#111827
 style G fill:#fecaca,color:#111827
```

## 2. Search Repository Set IDs

**Satellite UI**

Open **Content → Red Hat Repositories**. Search available repositories for **Red Hat Enterprise Linux 10 for x86_64**. Locate BaseOS (RPMs) and AppStream (RPMs). Search separately for **Satellite Client 6 for RHEL 10 x86_64 (RPMs)**. Check enabled repositories too. Match by name and architecture in the UI. Use Hammer for numeric set IDs.

**Procedure and commands**

```bash
hammer repository-set list \
  --organization "KUBINFRA" \
  --product "Red Hat Enterprise Linux for x86_64" \
  --per-page 1000 | grep -Ei 'Enterprise Linux 10 for x86_64 - (BaseOS|AppStream) \(RPMs\)|Satellite Client 6.*RHEL 10.*\(RPMs\)'
```
```bash
[root@satellite ~]# hammer repository-set list \
  --organization "KUBINFRA" \
  --product "Red Hat Enterprise Linux for x86_64" \
  --per-page 1000 | grep -Ei 'Enterprise Linux 10 for x86_64 - (BaseOS|AppStream) \(RPMs\)|Satellite Client 6.*RHEL 10.*\(RPMs\)'
21548 | yum       | Red Hat Enterprise Linux 10 for x86_64 - AppStream (RPMs)
21542 | yum       | Red Hat Enterprise Linux 10 for x86_64 - BaseOS (RPMs)
23147 | yum       | Red Hat Satellite Client 6 for RHEL 10 x86_64 (RPMs)
```


## 3. Enable repositories

**Satellite UI**

Under **Content → Red Hat Repositories**, expand each available RPM set. For BaseOS and AppStream choose **x86_64** and release **10**. Click **+** to enable each. Enable the RHEL 10 x86_64 Satellite Client RPM entry. Confirm all three appear under enabled repositories. Skip Debug, Source, ISO and Kickstart entries.

**Procedure and commands**

**Skip on your current server.** On a fresh setup, enable only missing repositories after confirming the set IDs.

### BaseOS

```bash
hammer repository-set enable --organization "KUBINFRA" --id 21542 --basearch "x86_64" --releasever "10"
```

### AppStream

```bash
hammer repository-set enable --organization "KUBINFRA" --id 21548 --basearch "x86_64" --releasever "10"
```

### Satellite Client

```bash
hammer repository-set enable --organization "KUBINFRA" --id 23147
```

## 4. List enabled Repository IDs (Already created here)

**Satellite UI**

Go to **Content → Products → Red Hat Enterprise Linux for x86_64 → Repositories**. Open each of the three entries and compare the content label and upstream URL. Check the release is 10 for BaseOS and AppStream. Use the command below for the numeric IDs.

**Procedure and commands**

```bash
hammer repository list \
  --organization "KUBINFRA" \
  --per-page 1000 | grep -E 'rhel-10-for-x86_64-(baseos|appstream)-rpms|satellite-client-6-for-rhel-10-x86_64-rpms'
```
out
```bash
[root@satellite ~]# hammer repository list \
  --organization "KUBINFRA" \
  --per-page 1000 | grep -E 'rhel-10-for-x86_64-(baseos|appstream)-rpms|satellite-client-6-for-rhel-10-x86_64-rpms'
41 | Red Hat Enterprise Linux 10 for x86_64 - AppStream RPMs 10                       | Red Hat Enterprise Linux for x86_64                           | yum          | rhel-10-for-x86_64-appstream-rpms          | https://cdn.redhat.com/content/dist/rhel10/10/x86_64/appstream/os
40 | Red Hat Enterprise Linux 10 for x86_64 - BaseOS RPMs 10                          | Red Hat Enterprise Linux for x86_64                           | yum          | rhel-10-for-x86_64-baseos-rpms             | https://cdn.redhat.com/content/dist/rhel10/10/x86_64/baseos/os
42 | Red Hat Satellite Client 6 for RHEL 10 x86_64 RPMs                               | Red Hat Enterprise Linux for x86_64                           | yum          | satellite-client-6-for-rhel-10-x86_64-rpms | https://cdn.redhat.com/content/dist/layered/rhel10/x86_64/sat-client/6/os
[root@satellite ~]#
```




Check the labels against step 1. Select the rolling release 10 repositories for this lab. Stop if the IDs point to different content.

## 5. Set the download policy to immediate

**Satellite UI**

Open **Content → Products → Red Hat Enterprise Linux for x86_64 → Repositories**. Select one repository, edit **Download Policy**, choose **Immediate** and save. Repeat for the other two. Check disk capacity on the server before synchronizing.

**Procedure and commands**

With **immediate**, Satellite downloads all RPMs in the repository during synchronization. With **on demand**, it can fetch RPMs when clients request them. Check available storage before changing the policy. The first full download can take considerable time.

```bash
df -h /var/lib/pulp
```

Record the previous sync time, policy, RPM count and errata count for comparison.

```bash
hammer repository info --id 40
hammer repository info --id 41
hammer repository info --id 42
```


```bash
hammer repository update --id 40 --download-policy immediate
hammer repository update --id 41 --download-policy immediate
hammer repository update --id 42 --download-policy immediate
```

## 6. Synchronize all three repositories

**Satellite UI**

Go to **Content → Sync Status**. Expand the product and select only the three RHEL 10 repositories. Click **Synchronize Now**. Watch each row until complete. Selecting the entire product could include RHEL 9 content.

**Procedure and commands**

```bash
hammer repository synchronize --id 40
hammer repository synchronize --id 41
hammer repository synchronize --id 42
```

Wait for each task to finish. If a task fails, open **Monitor → Tasks** and resolve the error before publishing.

## 7. Verify synchronization status

**Satellite UI**

On **Content → Sync Status**, inspect each result and last synchronization time. Open the corresponding task under **Monitor → Tasks** if a sync is incomplete. Under **Content → Products → Red Hat Enterprise Linux for x86_64 → Repositories**, open each entry to inspect content counts. Use **Content → Packages** to look up an RPM such as openssl.

**Procedure and commands**

```bash
hammer repository info --id 40
hammer repository info --id 41
hammer repository info --id 42
```

Confirm a successful recent sync for each repository with immediate download policy. Cross-check **Content → Sync Status**. Counts alone cannot prove which RPMs changed. Use the version comparison in step 15.

## 8. Identify the Content View used by each host

**Satellite UI**

Open **Hosts → All Hosts** and select a pilot. Inspect **Content** and the host overview for the assigned view, environment and content source. Then open **Content → Content Views → assigned view → Versions**. Record the version carrying the target environment badge. Repeat for each group of hosts.

**Procedure and commands**

```bash
hammer host list --organization "KUBINFRA"
hammer content-view list --organization "KUBINFRA"
hammer lifecycle-environment list --organization "KUBINFRA"
hammer activation-key list --organization "KUBINFRA"
hammer host-collection list --organization "KUBINFRA"
hammer location list
```
out
```bash
root@satellite ~]# hammer content-view list --organization "KUBINFRA"
----------------|---------------------------|---------------------------|-----------|---------|---------------------|--------------------
CONTENT VIEW ID | NAME                      | LABEL                     | COMPOSITE | ROLLING | LAST PUBLISHED      | REPOSITORY IDS
----------------|---------------------------|---------------------------|-----------|---------|---------------------|--------------------
8               | CCV_RHEL10                | ccv_rhel10                | yes       | no      | 2026/12/04 17:39:03 | 47, 48, 51
5               | CV_RHEL10_OS              | cv_rhel10_os              | no        | no      | 2026/12/04 17:28:44 | 40, 41
7               | CV_RHEL10_TOOLS           | cv_rhel10_tools           | no        | no      | 2026/12/04 17:29:43 | 42
2               | CV_RHEL9                  | cv_rhel9                  | no        | no      | 2026/11/25 18:31:27 | 4, 5, 6
1               | Default Organization View | Default_Organization_View | no        | no      | 2026/11/25 14:16:17 |
6               | hi                        | hi                        | no        | no      | 2026/12/04 17:26:09 | 40, 41
3               | sree                      | sree                      | no        | no      | 2026/11/25 18:39:16 | 4, 5, 6
4               | sreejithpatch             | sreejithpatch             | yes       | no      |                     | 9, 7, 8, 24, 23, 22
----------------|---------------------------|---------------------------|-----------|---------|---------------------|--------------------

```



In **Hosts → All Hosts**, open the target host and check its Content View and lifecycle environment under Content. Record its current version. Run the relevant lookup below for each existing view.

```bash
hammer content-view info --organization "KUBINFRA" --name "CV_RHEL10_OS"
```

```bash
hammer content-view info --organization "KUBINFRA" --name "CV_RHEL10_TOOLS"
```

```bash
hammer content-view info --organization "KUBINFRA" --name "CCV_RHEL10""
```

outputs

```bash
[root@satellite ~]# hammer content-view info --organization "KUBINFRA" --name "CV_RHEL10_OS"
Id:                     5
Name:                   CV_RHEL10_OS
Label:                  cv_rhel10_os
Composite:              no
Rolling:                no
Description:            RHEL 10 x86_64 BaseOS and AppStream
Content Host Count:     0
Solve Dependencies:     no
Organization:           KUBINFRA
Yum Repositories:
 1) Id:    40
    Name:  Red Hat Enterprise Linux 10 for x86_64 - BaseOS RPMs 10
    Label: Red_Hat_Enterprise_Linux_10_for_x86_64_-_BaseOS_RPMs_10
 2) Id:    41
    Name:  Red Hat Enterprise Linux 10 for x86_64 - AppStream RPMs 10
    Label: Red_Hat_Enterprise_Linux_10_for_x86_64_-_AppStream_RPMs_10
Lifecycle Environments:
 1) Id:   1
    Name: Library
 2) Id:   2
    Name: DEV
Versions:
 1) Id:        5
    Version:   1.0
    Published: 2026/12/04 17:28:44

[root@satellite ~]# hammer content-view info --organization "KUBINFRA" --name "CV_RHEL10_TOOLS"
Id:                     7
Name:                   CV_RHEL10_TOOLS
Label:                  cv_rhel10_tools
Composite:              no
Rolling:                no
Description:            Satellite Client 6 for RHEL 10 x86_64
Content Host Count:     0
Solve Dependencies:     no
Organization:           KUBINFRA
Yum Repositories:
 1) Id:    42
    Name:  Red Hat Satellite Client 6 for RHEL 10 x86_64 RPMs
    Label: Red_Hat_Satellite_Client_6_for_RHEL_10_x86_64_RPMs
Lifecycle Environments:
 1) Id:   1
    Name: Library
 2) Id:   2
    Name: DEV
Versions:
 1) Id:        6
    Version:   1.0
    Published: 2026/12/04 17:29:43

[root@satellite ~]# hammer content-view info --organization "KUBINFRA" --name "CCV_RHEL10"
Id:                     8
Name:                   CCV_RHEL10
Label:                  ccv_rhel10
Composite:              yes
Rolling:                no
Description:            RHEL 10 composite: OS plus Satellite client
Content Host Count:     1
Solve Dependencies:     no
Organization:           KUBINFRA
Yum Repositories:
 1) Id:    47
    Name:  Red Hat Enterprise Linux 10 for x86_64 - BaseOS RPMs 10
    Label: Red_Hat_Enterprise_Linux_10_for_x86_64_-_BaseOS_RPMs_10
 2) Id:    48
    Name:  Red Hat Enterprise Linux 10 for x86_64 - AppStream RPMs 10
    Label: Red_Hat_Enterprise_Linux_10_for_x86_64_-_AppStream_RPMs_10
 3) Id:    51
    Name:  Red Hat Satellite Client 6 for RHEL 10 x86_64 RPMs
    Label: Red_Hat_Satellite_Client_6_for_RHEL_10_x86_64_RPMs
Lifecycle Environments:
 1) Id:   1
    Name: Library
 2) Id:   2
    Name: DEV
Versions:
 1) Id:        7
    Version:   1.0
    Published: 2026/12/04 17:39:03
Components:
 1) Id:                          5
    Name:                        CV_RHEL10_OS 1.0
    Latest version:              yes
    Not yet published:           no
    Always update to the latest: yes
 2) Id:                          6
    Name:                        CV_RHEL10_TOOLS 1.0
    Latest version:              yes
    Not yet published:           no
    Always update to the latest: yes
Activation Keys:
 1) AK_RHEL10_DEV

```


## 9. Create the lifecycle path once

**Satellite UI**

Go to **Content → Lifecycle Environments**. Check the existing path first. If absent, choose **Create Environment Path** from Library, enter **DEV** and label **dev**, then save. Use **Add New Environment** after DEV for **TEST** with label **test**, then after TEST for **PROD** with label **prod**. Verify one continuous path.

**Procedure and commands**

Reuse the RHEL 9 environments if they already follow Library → DEV → TEST → PROD. Create only missing environments in order.

```bash
hammer lifecycle-environment create --organization "KUBINFRA" --name "DEV" --label "dev" --prior "Library"
```


```bash
hammer lifecycle-environment create --organization "KUBINFRA" --name "TEST" --label "test" --prior "DEV"
```


```bash
hammer lifecycle-environment create --organization "KUBINFRA" --name "PROD" --label "prod" --prior "TEST"
```


```bash
hammer lifecycle-environment list --organization "KUBINFRA"
```

## 10. Create and publish the standard Content View

# Creating CV_RHEL10_OS and CV_RHEL10_TOOLS in the Satellite UI

## Create CV_RHEL10_OS

1. Go to **Content → Content Views**.
2. Click **Create content view**.
3. Enter:
   - **Name:** `CV_RHEL10_OS`
   - **Label:** `cv_rhel10_os`
   - **Description:** `RHEL 10 x86_64 BaseOS and AppStream`
4. Leave **Composite** unchecked.
5. Click **Save**.
6. Open the **Repositories** tab.
7. Select these two repositories:
   - Red Hat Enterprise Linux 10 for x86_64 - BaseOS RPMs 10 (ID 40)
   - Red Hat Enterprise Linux 10 for x86_64 - AppStream RPMs 10 (ID 41)
8. Click **Add repositories**.
9. Confirm both repositories appear in the list.
10. Click **Publish new version**, enter a description such as `Baseline RHEL 10 OS content`, and publish to **Library**.
11. Open the **Versions** tab and confirm the build completed.

---

## Create CV_RHEL10_TOOLS

1. Go to **Content → Content Views**.
2. Click **Create content view**.
3. Enter:
   - **Name:** `CV_RHEL10_TOOLS`
   - **Label:** `cv_rhel10_tools`
   - **Description:** `Satellite Client 6 for RHEL 10 x86_64`
4. Leave **Composite** unchecked.
5. Click **Save**.
6. Open the **Repositories** tab.
7. Select this repository:
   - Red Hat Satellite Client 6 for RHEL 10 x86_64 RPMs (ID 42)
8. Click **Add repositories**.
9. Click **Publish new version**, enter a description such as `Baseline Satellite client content`, and publish to **Library**.
10. Open the **Versions** tab and confirm the build completed.

---

## Check the existing views

If the views already exist, go to **Content → Content Views**, open each view, and check the **Repositories** tab. Compare it with the lists above. Also check the **Versions** tab for a published version.



---
## Command line options

```bash
R10_BASE_ID=40
R10_APP_ID=41
R10_CLIENT_ID=42
hammer content-view create --organization "KUBINFRA"   --name "CV_RHEL10_OS"   --label "cv_rhel10_os"   --description "RHEL 10 x86_64 BaseOS and AppStream"   --repository-ids "${R10_BASE_ID},${R10_APP_ID}"
hammer content-view create --organization "KUBINFRA"   --name "CV_RHEL10_TOOLS"   --label "cv_rhel10_tools"   --description "Satellite Client 6 for RHEL 10 x86_64"   --repository-ids "${R10_CLIENT_ID}"

```
Validate

```bash
hammer content-view info --organization "KUBINFRA" --name "CV_RHEL10_OS"
hammer content-view info --organization "KUBINFRA" --name "CV_RHEL10_TOOLS"
```

# CCV_RHEL10 Composite Content View: Commands and Outputs

Organization: `KUBINFRA`
Satellite host: `satellite`

---

## 1. Shell variables from the history

<img width="1167" height="196" alt="image" src="https://github.com/user-attachments/assets/b43d8a91-1a89-469f-b450-dedcee61d789" />

These were set earlier in the session:

```bash
CV_OS_ID=5
CV_TOOLS_ID=7
```

| Variable | Content view ID | Name | Purpose |
|---|---|---|---|
| `CV_OS_ID` | 5 | `CV_RHEL10_OS` | RHEL 10 BaseOS and AppStream |
| `CV_TOOLS_ID` | 7 | `CV_RHEL10_TOOLS` | Satellite Client 6 for RHEL 10 |

---

## 2. List all content views

```bash
hammer content-view list --organization "KUBINFRA"
```

**Purpose:** Shows every content view in the organization with its ID, whether it is composite, and when it was last published. Use this to confirm which ID belongs to which view.

**Output:**

```
----------------|---------------------------|---------------------------|-----------|---------|---------------------|--------------------
CONTENT VIEW ID | NAME                      | LABEL                     | COMPOSITE | ROLLING | LAST PUBLISHED      | REPOSITORY IDS
----------------|---------------------------|---------------------------|-----------|---------|---------------------|--------------------
8               | CCV_RHEL10                | ccv_rhel10                | yes       | no      | 2026/12/04 17:39:03 | 47, 48, 51
5               | CV_RHEL10_OS              | cv_rhel10_os              | no        | no      | 2026/12/04 17:28:44 | 40, 41
7               | CV_RHEL10_TOOLS           | cv_rhel10_tools           | no        | no      | 2026/12/04 17:29:43 | 42
2               | CV_RHEL9                  | cv_rhel9                  | no        | no      | 2026/11/25 18:31:27 | 4, 5, 6
1               | Default Organization View | Default_Organization_View | no        | no      | 2026/11/25 14:16:17 |
6               | hi                        | hi                        | no        | no      | 2026/12/04 17:26:09 | 40, 41
3               | sree                      | sree                      | no        | no      | 2026/11/25 18:39:16 | 4, 5, 6
4               | sreejithpatch             | sreejithpatch             | yes       | no      |                     | 9, 7, 8, 24, 23, 22
----------------|---------------------------|---------------------------|-----------|---------|---------------------|--------------------
```

**Key finding:** `CCV_RHEL10` already exists as content view **ID 8**, and it is already published. The create step in the history is therefore not needed.

---

## 3. Inspect the OS content view (ID 5)

```bash
hammer content-view info --organization "KUBINFRA" --id 5
```

**Purpose:** Shows the repositories, lifecycle environments, and versions for content view 5.

**Output:**

```
Id:                     5
Name:                   CV_RHEL10_OS
Label:                  cv_rhel10_os
Composite:              no
Rolling:                no
Description:            RHEL 10 x86_64 BaseOS and AppStream
Content Host Count:     0
Solve Dependencies:     no
Organization:           KUBINFRA
Yum Repositories:
 1) Id:    40
    Name:  Red Hat Enterprise Linux 10 for x86_64 - BaseOS RPMs 10
    Label: Red_Hat_Enterprise_Linux_10_for_x86_64_-_BaseOS_RPMs_10
 2) Id:    41
    Name:  Red Hat Enterprise Linux 10 for x86_64 - AppStream RPMs 10
    Label: Red_Hat_Enterprise_Linux_10_for_x86_64_-_AppStream_RPMs_10
Lifecycle Environments:
 1) Id:   1
    Name: Library
 2) Id:   2
    Name: DEV
Versions:
 1) Id:        5
    Version:   1.0
    Published: 2026/12/04 17:28:44
```

---

## 4. Inspect the tools content view (ID 7)

```bash
hammer content-view info --organization "KUBINFRA" --id 7
```

**Purpose:** Shows the repository, lifecycle environments, and versions for content view 7.

**Output:**

```
Id:                     7
Name:                   CV_RHEL10_TOOLS
Label:                  cv_rhel10_tools
Composite:              no
Rolling:                no
Description:            Satellite Client 6 for RHEL 10 x86_64
Content Host Count:     0
Solve Dependencies:     no
Organization:           KUBINFRA
Yum Repositories:
 1) Id:    42
    Name:  Red Hat Satellite Client 6 for RHEL 10 x86_64 RPMs
    Label: Red_Hat_Satellite_Client_6_for_RHEL_10_x86_64_RPMs
Lifecycle Environments:
 1) Id:   1
    Name: Library
 2) Id:   2
    Name: DEV
Versions:
 1) Id:        6
    Version:   1.0
    Published: 2026/12/04 17:29:43
```

---

## 5. Commands from the history (lines 335 to 342)

| Line | Command | Status |
|---|---|---|
| 335 | `hammer content-view create ... --name "CCV_RHEL10" --composite` | **Already done.** The view exists as ID 8. Do not run again. |
| 339 | `hammer content-view component add ... --component-content-view-ids "${CV_OS_ID},${CV_TOOLS_ID}"` | **Skip.** It passes both IDs in one plural flag, which is not the documented form. Lines 340 and 341 do the same job. |
| 340 | `hammer content-view component add ... --component-content-view-id "$CV_OS_ID" --latest` | Adds the OS view. Run only if it is not already a component. |
| 341 | `hammer content-view component add ... --component-content-view-id "$CV_TOOLS_ID" --latest` | Adds the tools view. Run only if it is not already a component. |
| 342 | `hammer content-view component list ... --composite-content-view "CCV_RHEL10"` | Check the current components. Run this first. |

---

## 6. Recommended commands

# Creating a Composite Content View in Red Hat Satellite

## What is a composite content view?

A **composite content view** (CCV) combines one or more **component content views** into a single view. Each component holds repositories, and the composite lets you deliver them together to hosts as one consistent set of content.

Use a composite when you want to:

- Combine an OS content view with a tools or application content view.
- Publish one versioned bundle that hosts consume.
- Promote a single, tested package set through lifecycle environments.

A composite does not hold repositories directly. It only references published versions of its components.

---

## Prerequisites

- Satellite Server with `hammer` CLI access (typically as `root`).
- An existing organization, for example `KUBINFRA`.
- Component content views that are already created and published at least once.

Check the component views and their IDs:

```bash
hammer content-view list --organization "KUBINFRA"
```

Record the IDs of the components:

```bash
CV_OS_ID=5
CV_TOOLS_ID=7
```

---

## Step 1: Create the composite content view

```bash
hammer content-view create \
  --organization "KUBINFRA" \
  --name "CCV_RHEL10" \
  --label "ccv_rhel10" \
  --composite \
  --description "RHEL 10 composite: OS plus Satellite client"
```

| Option | Meaning |
|---|---|
| `--organization` | Organization that owns the view |
| `--name` | Display name |
| `--label` | Unique internal identifier, used by the API |
| `--composite` | Marks the view as composite |
| `--description` | Optional note for administrators |

---

## Step 2: Add the component content views

Add each component with `--latest`, so the composite follows the newest published version of that component:

```bash
hammer content-view component add \
  --organization "KUBINFRA" \
  --composite-content-view "CCV_RHEL10" \
  --component-content-view-id "$CV_OS_ID" \
  --latest

hammer content-view component add \
  --organization "KUBINFRA" \
  --composite-content-view "CCV_RHEL10" \
  --component-content-view-id "$CV_TOOLS_ID" \
  --latest
```

- `--component-content-view-id` takes one ID per call. Repeat the command for each component.
- `--latest` tracks the newest version of the component. Without it, you must pin a specific version with `--component-content-view-version-id`.

---

## Step 3: Verify the components

```bash
hammer content-view component list \
  --organization "KUBINFRA" \
  --composite-content-view "CCV_RHEL10"
```

Confirm that every expected component appears before you publish.


# Publishing RHEL 10 Content Views in Red Hat Satellite

## Why publishing is needed

In Satellite, creating or editing a content view does not make its content available to hosts. The content view is only a definition: which repositories it includes and any filters applied. Publishing takes a snapshot of that definition and the synced repository content, and creates a numbered **version** (for example `1.0`).

Publishing is needed because:

- **Hosts consume versions, not definitions.** A host can only install packages from a published version that has been promoted to a lifecycle environment.
- **Versions are immutable.** A published version never changes, so every host using it gets the same package set.
- **Lifecycle promotion requires a version.** A version must exist before it can move from **Library** to environments such as `DEV`, `TEST`, or `PROD`.
- **Composite views depend on published components.** The composite `CCV_RHEL10` can only use published versions of its components, `CV_RHEL10_OS` and `CV_RHEL10_TOOLS`.
- **Changes need a new version.** After you add repositories, change filters, or sync new content, republish so hosts receive the change.

Publishing does not download content. Sync the repositories first (**Content → Red Hat Repositories**), then publish.

---

## Publish commands

### 1. CV_RHEL10_OS

```bash
hammer content-view publish \
  --organization "KUBINFRA" \
  --name "CV_RHEL10_OS" \
  --description "Initial RHEL 10 OS baseline"
```

Publishes the OS content view with BaseOS and AppStream (repositories 40 and 41). This is the first component of the composite.

### 2. CV_RHEL10_TOOLS

```bash
hammer content-view publish \
  --organization "KUBINFRA" \
  --name "CV_RHEL10_TOOLS" \
  --description "Initial RHEL 10 tools baseline"
```

Publishes the tools content view with Satellite Client 6 (repository 42). This is the second component of the composite.

### 3. CCV_RHEL10 (composite)

```bash
hammer content-view publish \
  --organization "KUBINFRA" \
  --name "CCV_RHEL10" \
  --description "Initial RHEL 10 composite baseline"
```

Publishes the composite, which bundles the latest published versions of `CV_RHEL10_OS` and `CV_RHEL10_TOOLS`. Publish the two components first so the composite picks up their current versions.

---

## Order of operations

1. Sync the RHEL 10 repositories.
2. Publish `CV_RHEL10_OS` and `CV_RHEL10_TOOLS`.
3. Publish `CCV_RHEL10`.
4. Promote the `CCV_RHEL10` version to the lifecycle environment that hosts will use.

---

## Check existing versions

Before publishing again, check whether a version already exists, because each publish creates a new version:

```bash
hammer content-view version list \
  --organization "KUBINFRA" \
  --content-view "CV_RHEL10_OS"

hammer content-view version list \
  --organization "KUBINFRA" \
  --content-view "CV_RHEL10_TOOLS"

hammer content-view version list \
  --organization "KUBINFRA" \
  --content-view "CCV_RHEL10"
```
out
```bash
[root@satellite ~]# hammer content-view version list \
  --organization "KUBINFRA" \
  --content-view "CV_RHEL10_OS"
---|------------------|---------|-----------------------------|-----------------------
ID | NAME             | VERSION | DESCRIPTION                 | LIFECYCLE ENVIRONMENTS
---|------------------|---------|-----------------------------|-----------------------
5  | CV_RHEL10_OS 1.0 | 1.0     | Initial RHEL 10 OS baseline | Library, DEV
---|------------------|---------|-----------------------------|-----------------------
[root@satellite ~]#
hammer content-view version list \
  --organization "KUBINFRA" \
  --content-view "CV_RHEL10_TOOLS"
---|---------------------|---------|--------------------------------|-----------------------
ID | NAME                | VERSION | DESCRIPTION                    | LIFECYCLE ENVIRONMENTS
---|---------------------|---------|--------------------------------|-----------------------
6  | CV_RHEL10_TOOLS 1.0 | 1.0     | Initial RHEL 10 tools baseline | Library, DEV
---|---------------------|---------|--------------------------------|-----------------------
[root@satellite ~]# hammer content-view version list \
  --organization "KUBINFRA" \
  --content-view "CCV_RHEL10"
---|----------------|---------|------------------------------------|-----------------------
ID | NAME           | VERSION | DESCRIPTION                        | LIFECYCLE ENVIRONMENTS
---|----------------|---------|------------------------------------|-----------------------
7  | CCV_RHEL10 1.0 | 1.0     | Initial RHEL 10 composite baseline | Library, DEV
---|----------------|---------|------------------------------------|-----------------------


```

Based on your earlier `hammer content-view list` output, all three views already have a published version. Publish again only when you need a new baseline or after you change repositories, filters, or synced content.

---

## Verification

```bash
hammer content-view info --organization "KUBINFRA" --name "CCV_RHEL10"
```

Check the **Versions** section for the new version and its lifecycle environment.


---

## Step 5: Promote to a lifecycle environment

Hosts consume content only from a lifecycle environment, so promote the new version:

```bash
hammer content-view version promote \
  --organization "KUBINFRA" \
  --content-view "CCV_RHEL10" \
  --version "1.0" \
  --to-lifecycle-environment "DEV"
```

Replace `DEV` with the environment you want, and `1.0` with the version number from the publish output.

---

## Step 6: Verify the composite

```bash
hammer content-view info \
  --organization "KUBINFRA" \
  --name "CCV_RHEL10"
```

Check the **Versions** section and confirm the lifecycle environments.

---


# Patching RHEL 10 Hosts in DEV: Sync, Publish, and Promote

```bash
[root@satellite ~]# hammer repository list \
  --organization "KUBINFRA" \
  --per-page 1000 | grep -E 'rhel-10-for-x86_64-(baseos|appstream)-rpms|satellite-client-6-for-rhel-10-x86_64-rpms'
41 | Red Hat Enterprise Linux 10 for x86_64 - AppStream RPMs 10                       | Red Hat Enterprise Linux for x86_64                           | yum          | rhel-10-for-x86_64-appstream-rpms          | https://cdn.redhat.com/content/dist/rhel10/10/x86_64/appstream/os
40 | Red Hat Enterprise Linux 10 for x86_64 - BaseOS RPMs 10                          | Red Hat Enterprise Linux for x86_64                           | yum          | rhel-10-for-x86_64-baseos-rpms             | https://cdn.redhat.com/content/dist/rhel10/10/x86_64/baseos/os
42 | Red Hat Satellite Client 6 for RHEL 10 x86_64 RPMs                               | Red Hat Enterprise Linux for x86_64                           | yum          | satellite-client-6-for-rhel-10-x86_64-rpms | https://cdn.redhat.com/content/dist/layered/rhel10/x86_64/sat-client/6/os
```


## Step 1: Confirm the sync finished

Check that the three RHEL 10 repositories have synced successfully.

```bash
hammer repository info --organization "KUBINFRA" --id 40
hammer repository info --organization "KUBINFRA" --id 41
hammer repository info --organization "KUBINFRA" --id 42
```

Check these fields in each output:

- **Last Sync:** shows a recent date and time.
- **Status:** shows `Success`.

If a sync is still running, wait for it to finish before continuing. Publishing before the sync completes produces a version that does not contain the new packages.

---

## Step 2: Republish the component views

Publish the OS and tools content views so they include the newly synced content.

```bash
hammer content-view publish \
  --organization "KUBINFRA" \
  --name "CV_RHEL10_OS" \
  --description "RHEL 10 OS update after sync"

hammer content-view publish \
  --organization "KUBINFRA" \
  --name "CV_RHEL10_TOOLS" \
  --description "RHEL 10 tools update after sync"
```

Each command creates a new version of the component. Based on your earlier output, this is version 2.0 of each view.

---

## Step 3: Republish the composite

Publish the composite so it picks up the new component versions.

```bash
hammer content-view publish \
  --organization "KUBINFRA" \
  --name "CCV_RHEL10" \
  --description "RHEL 10 composite update after sync"
```

The components were added with `--latest`, so this version includes the new component versions.

Confirm the new version exists:

```bash
hammer content-view version list \
  --organization "KUBINFRA" \
  --content-view "CCV_RHEL10"
```

```bash
[root@satellite ~]# hammer content-view version list \
  --organization "KUBINFRA" \
  --content-view "CCV_RHEL10"
---|----------------|---------|-------------------------------------|-----------------------
ID | NAME           | VERSION | DESCRIPTION                         | LIFECYCLE ENVIRONMENTS
---|----------------|---------|-------------------------------------|-----------------------
10 | CCV_RHEL10 2.0 | 2.0     | RHEL 10 composite update after sync | Library
7  | CCV_RHEL10 1.0 | 1.0     | Initial RHEL 10 composite baseline  | DEV
---|----------------|---------|-------------------------------------|-----------------------
[root@satellite ~]#  hammer content-view version list \
  --organization "KUBINFRA" \
  --content-view "CV_RHEL10_OS"
---|------------------|---------|------------------------------|-----------------------
ID | NAME             | VERSION | DESCRIPTION                  | LIFECYCLE ENVIRONMENTS
---|------------------|---------|------------------------------|-----------------------
8  | CV_RHEL10_OS 2.0 | 2.0     | RHEL 10 OS update after sync | Library
5  | CV_RHEL10_OS 1.0 | 1.0     | Initial RHEL 10 OS baseline  | DEV
---|------------------|---------|------------------------------|-----------------------
[root@satellite ~]# hammer content-view version list \
  --organization "KUBINFRA" \
  --content-view "CV_RHEL10_TOOLS"
---|---------------------|---------|---------------------------------|-----------------------
ID | NAME                | VERSION | DESCRIPTION                     | LIFECYCLE ENVIRONMENTS
---|---------------------|---------|---------------------------------|-----------------------
9  | CV_RHEL10_TOOLS 2.0 | 2.0     | RHEL 10 tools update after sync | Library
6  | CV_RHEL10_TOOLS 1.0 | 1.0     | Initial RHEL 10 tools baseline  | DEV
---|---------------------|---------|---------------------------------|-----------------------


```



---

## Step 4: Promote the new composite version to DEV

Find the new version number in the output from Step 3. Based on your earlier output, this is `2.0`. Then promote it:

```bash
hammer content-view version promote \
  --organization "KUBINFRA" \
  --content-view "CCV_RHEL10" \
  --version "2.0" \
  --to-lifecycle-environment "DEV"
```

Promoting the composite moves the update into DEV. Hosts registered to `CCV_RHEL10` in DEV can receive the new packages only after this step.






# Tagging and Patching RHEL 10 Hosts in DEV (Example: ipa.kubinfra.com)

## Overview

```mermaid
flowchart TD
    A[Sync RHEL 10 repos] --> B[Publish CV_RHEL10_OS and CV_RHEL10_TOOLS]
    B --> C[Publish CCV_RHEL10]
    C --> D[Promote CCV_RHEL10 4.0 to DEV]
    D --> E[Assign hosts to dev / ccv_rhel10]
    E --> F{Host status}
    F -->|Error or Warning| G[Investigate host]
    F -->|OK| H[Patch host]
    G --> H
    H --> I[Reboot if needed]
    I --> J[Verify in Satellite and on host]
```

---

## Part 1: Where the name `dev/ccv_rhel10` comes from

`hammer host list` shows labels, not display names:

| Display name | Label | Used as |
|---|---|---|
| DEV | `dev` | Lifecycle environment label |
| CCV_RHEL10 | `ccv_rhel10` | Content view label |

Confirm the labels:

```bash
hammer lifecycle-environment list --organization "KUBINFRA"
hammer content-view list --organization "KUBINFRA"
```

In commands, use the display names (`DEV`, `CCV_RHEL10`). In the list output, the format is `<environment label>/<content view label>`.

---

## Part 2: Confirm the host is in DEV


```bash
[root@satellite ~]# hammer host list --organization "KUBINFRA"
---|------------------------|------------------|------------|--------------|-------------------|---------------|---------------------------|--------------------------------|------------------------
ID | NAME                   | OPERATING SYSTEM | HOST GROUP | IP           | MAC               | GLOBAL STATUS | CONTENT VIEW ENVIRONMENTS | MULTI CONTENT VIEW ENVIRONMENT | LAST CHECKIN
---|------------------------|------------------|------------|--------------|-------------------|---------------|---------------------------|--------------------------------|------------------------
2  | ipa.kubinfra.com       | RedHat 10.3      |            | 192.168.0.30 | bc:24:11:47:ae:b6 | Error         | dev/ccv_rhel10            | no                             | 2026-12-25 11:18:58 UTC
1  | satellite.kubinfra.com | RHEL 9.9         |            | 192.168.0.35 | bc:24:11:ad:4d:b9 | Warning       |                           | no                             |
---|------------------------|------------------|------------|--------------|-------------------|---------------|---------------------------|--------------------------------|------------------------


```

Host: `ipa.kubinfra.com`, ID `2`. The list already shows `dev/ccv_rhel10`, so the host is assigned. Confirm the details:

```bash
hammer host info --id 2 | grep -iE "content view|lifecycle"
```

Expected output:

- Content View: `CCV_RHEL10`
- Lifecycle Environment: `DEV`

If either value is different, update the host:

```bash
hammer host update \
  --id 2 \
  --organization "KUBINFRA" \
  --content-view "CCV_RHEL10" \
  --lifecycle-environment "DEV"
```

Do not assign `satellite.kubinfra.com` (ID 1) to DEV. It is the Satellite server itself and has no content view.

---

## Part 3: Tag additional hosts to DEV

### One host at a time

```bash
hammer host update \
  --name "<host-fqdn>" \
  --organization "KUBINFRA" \
  --content-view "CCV_RHEL10" \
  --lifecycle-environment "DEV"
```

### Many hosts at once

Create `hosts.txt` with one FQDN per line:

```bash
cat > hosts.txt << 'EOF'
ipa.kubinfra.com
host2.kubinfra.com
host3.kubinfra.com
EOF
```

Run the update for each host:

```bash
for h in $(cat hosts.txt); do
  hammer host update \
    --name "$h" \
    --organization "KUBINFRA" \
    --content-view "CCV_RHEL10" \
    --lifecycle-environment "DEV"
done
```

### New hosts (recommended)

Create an activation key so new hosts join DEV at registration:

```bash
hammer activation-key create \
  --organization "KUBINFRA" \
  --name "ak-rhel10-dev" \
  --content-view "CCV_RHEL10" \
  --lifecycle-environment "DEV"
```

Register each new host with that key.

---

## Part 4: Patch ipa.kubinfra.com

### Step 4.1: Find out why the host shows Error

```bash
hammer host info --id 2
```

Check the **Subscription status**, **Errata status**, and **Configuration status** fields, and note any error text.

### Step 4.2: List applicable errata

```bash
hammer host errata list --host "ipa.kubinfra.com"
```

Note the errata IDs and whether any are security errata.

### Step 4.3: Refresh the host's subscription and repositories

Run on `ipa.kubinfra.com`:

```bash
subscription-manager refresh
subscription-manager status
dnf clean all
dnf repolist
```

- `subscription-manager status` should show **Overall Status: Current**.
- `dnf repolist` should list the BaseOS, AppStream, and Satellite Client repositories. If it lists none, the host is not receiving the content view. Check its registration before continuing.

### Step 4.4: Apply updates

Run on `ipa.kubinfra.com`:

```bash
dnf update -y
```

### Step 4.5: Check whether a reboot is needed

```bash
needs-restarting -r
```

If it reports that a reboot is required, reboot the host:

```bash
reboot
```

### Step 4.6: Verify on the host

After the host is back up, run on `ipa.kubinfra.com`:

```bash
cat /etc/redhat-release
dnf check-update
```

`dnf check-update` should show no pending updates, or only updates you chose to skip.

### Step 4.7: Verify in Satellite

```bash
hammer host info --id 2
hammer host errata list --host "ipa.kubinfra.com"
```

If all patch applied,nothing to update in host  then it looks like below:-
```bash
[root@satellite ~]# hammer host errata list --host "ipa.kubinfra.com"
---|------------|------|-------|------------
ID | ERRATUM ID | TYPE | TITLE | INSTALLABLE
---|------------|------|-------|------------
```
if patch not applied it looks like below:-

```bash
[root@satellite ~]# hammer host errata list --host "ipa.kubinfra.com"
------|------------------|----------|-----------------------------------------------------------------|------------
ID    | ERRATUM ID       | TYPE     | TITLE                                                           | INSTALLABLE
------|------------------|----------|-----------------------------------------------------------------|------------
35902 | RHSA-2026:121419 | security | Important: insights-core security update                        | true
35825 | RHSA-2026:121539 | security | Important: nss security and bug fix update                      | true
34528 | RHBA-2026:121958 | bugfix   | systemd bug fix and enhancement update                          | true
35976 | RHSA-2026:119898 | security | Important: buildah security update                              | true
35967 | RHSA-2026:119869 | security | Important: crun security update                                 | true
35937 | RHSA-2026:119868 | security | Important: podman security update                               | true
35908 | RHSA-2026:120230 | security | Important: criu security update                                 | true
35881 | RHSA-2026:119902 | security | Important: httpd security, bug fix, and enhancement update      | true
35838 | RHBA-2026:120196 | bugfix   | apr-util bug fix and enhancement update                         | true
35815 | RHSA-2026:120621 | security | Important: rhc security update                                  | true
34583 | RHSA-2026:120680 | security | Important: kernel security, bug fix, and enhancement update     | true
34570 | RHSA-2026:119897 | security | Moderate: cockpit security update                               | true
34559 | RHSA-2026:119886 | security | Important: samba security update                                | true
34548 | RHSA-2026:120622 | security | Important: sqlite security update                               | true
34546 | RHSA-2026:120002 | security | Important: sssd security update                                 | true
34472 | RHSA-2026:119878 | security | Important: grub2 security update                                | true
34613 | RHSA-2026:118837 | security | Important: shadow-utils security update                         | true
34527 | RHSA-2026:117766 | security | Important: kernel security, bug fix, and enhancement update     | true
35871 | RHBA-2026:116727 | bugfix   | nss bug fix and enhancement update                              | true
35814 | RHSA-2026:116552 | security | Critical: 389-ds-base security, bug fix, and enhancement update | true
34594 | RHSA-2026:116704 | security | Important: python-dns security update                           | true
34478 | RHSA-2026:116484 | security | Important: glibc security, bug fix, and enhancement update      | true
34475 | RHSA-2026:117426 | security | Important: libxml2 security update                              | true
34492 | RHSA-2026:115622 | security | Important: kernel security, bug fix, and enhancement update     | true
35884 | RHSA-2026:113963 | security | Important: podman security, bug fix, and enhancement update     | true
34504 | RHSA-2026:109967 | security | Moderate: iscsi-initiator-utils security update                 | true
34474 | RHSA-2026:109207 | security | Moderate: glib2 security update                                 | true
34609 | RHSA-2026:109164 | security | Critical: kernel security, bug fix, and enhancement update      | true
------|------------------|----------|-----------------------------------------------------------------|------------
```

The **Global Status** should return to `OK`, and the applied errata should no longer be listed as applicable.

---

## Part 5: Patch all DEV hosts at once

# Patching All DEV Hosts with Remote Execution

## What this does

Remote execution runs a job on many hosts from Satellite, so you don't have to log in to each one. For errata, Satellite runs `dnf update` for the chosen errata on every host that matches a search.

<img width="916" height="137" alt="image" src="https://github.com/user-attachments/assets/e47d97da-5b81-4e70-a9fb-5303d5578883" />


Your `hammer job-template list` output shows four templates:

| ID | Name | Provider | Use it when |
|---|---|---|---|
| 199 | Install Errata - Katello Script Default | script | You know the errata IDs. **Used in this guide.** |
| 200 | Install Errata - Katello Ansible Default | Ansible | Same as 199, but runs through Ansible |
| 201 | Install errata by search query - Katello Script Default | script | You want Satellite to pick errata by a search |
| 202 | Install errata by search query - Katello Ansible Default | Ansible | Same as 201, but runs through Ansible |

This guide uses **199**, because you already have the errata IDs from Part 4.2.

---

## Step 1: Check the host search

Confirm which hosts match the search before you run anything. Only `ipa.kubinfra.com` should appear:

```bash
hammer host list --organization "KUBINFRA" --search "lifecycle_environment = DEV"
```

If other hosts appear, they will be patched too. Check them first.

---

## Step 2: Check the job template inputs

Look at the inputs the template expects:

```bash
hammer job-template info --id 199
```

Find the input named `errata`. Confirm its expected format in the template details.

---

## Step 3: Get the errata IDs

Use the errata IDs from the host:

```bash
hammer host errata list --host "ipa.kubinfra.com"
```

Copy the values from the **ID** column, for example `RHSA-2026:1234`. Use only the security or bug errata you intend to apply. If there are several, separate them with commas and no spaces.

Set them in your shell:

```bash
ERRATA_IDS="RHSA-2026:1234,RHBA-2026:5678"
```

Replace these example IDs with your own.

---

## Step 4: Run the errata install job on all DEV hosts

```bash
hammer job-invocation create \
  --job-template "Install Errata - Katello Script Default" \
  --search-query "lifecycle_environment = DEV" \
  --inputs errata="$ERRATA_IDS"
```

What each option does:

- `--job-template` selects the template by name. You can use `--job-template-id 199` instead.
- `--search-query` selects the target hosts. Here, every host in the DEV environment.
- `--inputs errata=...` passes the errata IDs to the template.

The command returns a job ID.

---

# Running `dnf update -y` on DEV Hosts with Remote Execution

## What these two commands do

### Command 1: Test on one host

```bash
hammer job-invocation create \
  --job-template "Run Command - Script Default" \
  --search-query "name = ipa.kubinfra.com" \
  --inputs command='dnf update -y'
```

| Part | Meaning |
|---|---|
| `hammer job-invocation create` | Starts a new remote execution job from Satellite |
| `--job-template "Run Command - Script Default"` | Uses the built-in template that runs a shell command on each target host |
| `--search-query "name = ipa.kubinfra.com"` | Selects only the host `ipa.kubinfra.com` as the target |
| `--inputs command='dnf update -y'` | The command to run on the host. `dnf update -y` installs all available updates without asking for confirmation |

Satellite connects to the host over SSH, runs `dnf update -y`, and records the output. The command prints a job ID when it starts.

### Command 2: Run on all DEV hosts

```bash
hammer job-invocation create \
  --job-template "Run Command - Script Default" \
  --search-query "lifecycle_environment = DEV" \
  --inputs command='dnf update -y'
```

This is the same job, but the search selects every host in the **DEV** lifecycle environment. Run it only after the single-host test succeeds.

---




## Step 5: Check the job status

List recent jobs:

```bash
hammer job-invocation list
```

View one job's details and per-host results, replacing `<JOB_ID>` with the ID from Step 4:

```bash
hammer job-invocation info --id <JOB_ID>
```

Get the output from a single host, replacing `<HOST_ID>`:

```bash
hammer job-invocation output --id <JOB_ID> --host-id <HOST_ID>
```

A host with a failed job shows the error in its output. Fix it on the host, then run the job again on that host only.

---

## Step 6: Check which hosts need a reboot

On each patched host, or through a remote job, run:

```bash
needs-restarting -r
```

Reboot any host that reports a reboot is required:

```bash
reboot
```

For hosts that can't reboot right away, schedule the reboot for a maintenance window.

---

## Step 7: Verify in Satellite

```bash
hammer host list --organization "KUBINFRA" --search "lifecycle_environment = DEV"
```

The **GLOBAL STATUS** column should show `OK` for each host once the errata are applied. Hosts that still show `Error` need a new check with `hammer host info --id <HOST_ID>`.

---

## Notes

- Hosts only receive errata from the content view version in their environment. Here, that is `CCV_RHEL10 4.0` in DEV. Promote the version first, as described earlier.
- Run the job on `ipa.kubinfra.com` first, and check it, before running it on all DEV hosts. To do that, change `--search-query` to `"name = ipa.kubinfra.com"` for the first run.
- If remote execution fails with an SSH or connection error, check that the host is registered with Satellite and that the Satellite SSH key is installed on the host.
- Confirm flags for your version with `hammer job-invocation create --help`.



```bash
hammer content-view info --organization "KUBINFRA" --name "CCV_RHEL10"
hammer content-view component list --organization "KUBINFRA" --composite-content-view "CCV_RHEL10"
hammer content-view version list --organization "KUBINFRA" --content-view "CCV_RHEL10"
```

For a new lab, use the standard CV_RHEL10 from step 10 as one component containing all three repositories. A second design uses an OS component for 40 and 41 plus a separate Satellite Client component for 42. The second design lets you update either independently. Keep each repository in one component. Do not add CV_RHEL10 if existing components already supply the same repositories.


### 10A.5 Promote and register against the composite

**Use this path instead of steps 11–13 for new composite hosts.** Existing CCV hosts need no new registration. For a composite-only rollout, the component can stay in Library. Promote the composite to the environment where hosts consume it.

**Satellite UI** — In **CCV_RHEL10 → Versions**, promote the verified initial version to DEV. Under **Content → Activation Keys**, create a dedicated key for the environment and select **CCV_RHEL10**. Use **Repository Sets** to enable the three labels in step 14. Under **Host Collections**, associate the matching collection. Under **Hosts → Register Host**, choose that new key and the settings from step 13.

For a new setup the examples use separate keys and collections to isolate composite hosts from direct CV hosts. Confirm the label pairs with **hammer content-view-environment list** before creating keys. Use the actual labels if capitalization differs. Run only missing operations. For each stage register a pilot using step 14, then complete steps 17–19 before moving forward. TEST and PROD require the previous stage to pass.
#### DEV composite baseline


```bash
hammer content-view version promote --organization "KUBINFRA" \
  --content-view "CCV_RHEL10" --version "1.0" --to-lifecycle-environment "DEV"
hammer content-view-environment list --organization "KUBINFRA"
```


```bash
hammer activation-key create --organization "KUBINFRA" --name "AK_CCV_RHEL10_DEV" \
  --unlimited-hosts --content-view-environments "dev/ccv_rhel10"
hammer host-collection create --organization "KUBINFRA" --name "HC_CCV_RHEL10_DEV" --unlimited-hosts
hammer activation-key add-host-collection --organization "KUBINFRA" \
  --name "AK_CCV_RHEL10_DEV" --host-collection "HC_CCV_RHEL10_DEV"
hammer activation-key content-override --organization "KUBINFRA" --name "AK_CCV_RHEL10_DEV" \
  --content-label "rhel-10-for-x86_64-baseos-rpms" --value 1
hammer activation-key content-override --organization "KUBINFRA" --name "AK_CCV_RHEL10_DEV" \
  --content-label "rhel-10-for-x86_64-appstream-rpms" --value 1
hammer activation-key content-override --organization "KUBINFRA" --name "AK_CCV_RHEL10_DEV" \
  --content-label "satellite-client-6-for-rhel-10-x86_64-rpms" --value 1
hammer activation-key info --organization "KUBINFRA" --name "AK_CCV_RHEL10_DEV"
```


```bash
hammer host-registration generate-command --organization "KUBINFRA" --location "Warsaw-Lab" \
  --activation-keys "AK_CCV_RHEL10_DEV" --setup-remote-execution true \
  --setup-insights false --update-packages false --jwt-expiration 1 --insecure false
```


#### TEST composite baseline


```bash
hammer content-view version promote --organization "KUBINFRA" \
  --content-view "CCV_RHEL10" --version "1.0" --to-lifecycle-environment "TEST"
hammer content-view-environment list --organization "KUBINFRA"
```


```bash
hammer activation-key create --organization "KUBINFRA" --name "AK_CCV_RHEL10_TEST" \
  --unlimited-hosts --content-view-environments "test/ccv_rhel10"
hammer host-collection create --organization "KUBINFRA" --name "HC_CCV_RHEL10_TEST" --unlimited-hosts
hammer activation-key add-host-collection --organization "KUBINFRA" \
  --name "AK_CCV_RHEL10_TEST" --host-collection "HC_CCV_RHEL10_TEST"
hammer activation-key content-override --organization "KUBINFRA" --name "AK_CCV_RHEL10_TEST" \
  --content-label "rhel-10-for-x86_64-baseos-rpms" --value 1
hammer activation-key content-override --organization "KUBINFRA" --name "AK_CCV_RHEL10_TEST" \
  --content-label "rhel-10-for-x86_64-appstream-rpms" --value 1
hammer activation-key content-override --organization "KUBINFRA" --name "AK_CCV_RHEL10_TEST" \
  --content-label "satellite-client-6-for-rhel-10-x86_64-rpms" --value 1
hammer activation-key info --organization "KUBINFRA" --name "AK_CCV_RHEL10_TEST"
```


```bash
hammer host-registration generate-command --organization "KUBINFRA" --location "Warsaw-Lab" \
  --activation-keys "AK_CCV_RHEL10_TEST" --setup-remote-execution true \
  --setup-insights false --update-packages false --jwt-expiration 1 --insecure false
```


#### PROD composite baseline


```bash
hammer content-view version promote --organization "KUBINFRA" \
  --content-view "CCV_RHEL10" --version "1.0" --to-lifecycle-environment "PROD"
hammer content-view-environment list --organization "KUBINFRA"
```


```bash
hammer activation-key create --organization "KUBINFRA" --name "AK_CCV_RHEL10_PROD" \
  --unlimited-hosts --content-view-environments "prod/ccv_rhel10"
hammer host-collection create --organization "KUBINFRA" --name "HC_CCV_RHEL10_PROD" --unlimited-hosts
hammer activation-key add-host-collection --organization "KUBINFRA" \
  --name "AK_CCV_RHEL10_PROD" --host-collection "HC_CCV_RHEL10_PROD"
hammer activation-key content-override --organization "KUBINFRA" --name "AK_CCV_RHEL10_PROD" \
  --content-label "rhel-10-for-x86_64-baseos-rpms" --value 1
hammer activation-key content-override --organization "KUBINFRA" --name "AK_CCV_RHEL10_PROD" \
  --content-label "rhel-10-for-x86_64-appstream-rpms" --value 1
hammer activation-key content-override --organization "KUBINFRA" --name "AK_CCV_RHEL10_PROD" \
  --content-label "satellite-client-6-for-rhel-10-x86_64-rpms" --value 1
hammer activation-key info --organization "KUBINFRA" --name "AK_CCV_RHEL10_PROD"
```


```bash
hammer host-registration generate-command --organization "KUBINFRA" --location "Warsaw-Lab" \
  --activation-keys "AK_CCV_RHEL10_PROD" --setup-remote-execution true \
  --setup-insights false --update-packages false --jwt-expiration 1 --insecure false
```


For an existing host on a direct view, first verify composite content parity. If migration is intended, open **Hosts → All Hosts**, select a single pilot and use the content view environment change action to assign the matching environment and CCV_RHEL10. Refresh the subscription and verify repositories as in step 14. Changing an activation key does not reassign existing hosts.

## 11. Promote the initial baseline

**Satellite UI**

In **Content → Content Views → CV_RHEL10 → Versions**, find the baseline and use **⋮ → Promote** or open the version and choose **Promote**. Select only **DEV**, review and confirm. Verify the DEV badge. After validation repeat for TEST and later PROD using the same version.

**Procedure and commands**

Use 1.0 only if step 10 confirms it. For each stage complete steps 12–14 for that environment and validate a pilot using steps 17–19 before moving forward.
### DEV

```bash
hammer content-view version promote --organization "KUBINFRA" --content-view "CV_RHEL10" --version "1.0" --to-lifecycle-environment "DEV"
hammer content-view version list --organization "KUBINFRA" --content-view "CV_RHEL10"
hammer content-view-environment list --organization "KUBINFRA"
```

### TEST

```bash
hammer content-view version promote --organization "KUBINFRA" --content-view "CV_RHEL10" --version "1.0" --to-lifecycle-environment "TEST"
hammer content-view version list --organization "KUBINFRA" --content-view "CV_RHEL10"
hammer content-view-environment list --organization "KUBINFRA"
```

### PROD

```bash
hammer content-view version promote --organization "KUBINFRA" --content-view "CV_RHEL10" --version "1.0" --to-lifecycle-environment "PROD"
hammer content-view version list --organization "KUBINFRA" --content-view "CV_RHEL10"
hammer content-view-environment list --organization "KUBINFRA"
```

## 12. Create activation keys and host collections

**Satellite UI**

For each approved environment follow this table. Apply settings only to keys that should use the standard view.

| Environment | Content View | Activation key | Host collection |
|---|---|---|---|
| DEV | CV_RHEL10 | AK_RHEL10_DEV | HC_RHEL10_DEV |
| TEST | CV_RHEL10 | AK_RHEL10_TEST | HC_RHEL10_TEST |
| PROD | CV_RHEL10 | AK_RHEL10_PROD | HC_RHEL10_PROD |

1. Open **Hosts → Host Collections → Create Host Collection**. Enter the matching collection name, choose unlimited hosts and save.
2. Open **Content → Activation Keys → Create Activation Key**. Enter the matching key name, select unlimited hosts and assign the environment and CV_RHEL10. If the form uses a combined selector, select the matching environment/view pair. Save.
3. Open the key’s **Repository Sets** tab. Filter for repositories available in the assigned content. Select the three labels in step 14. Use **Select Action → Override to Enabled** or the equivalent per-row override. Verify all three overrides.
4. Open **Host Collections → Add**, select the matching collection and add it. Check the key’s details, repositories and collection before registering a host.

**Procedure and commands**

Run only the block for the promoted stage. Confirm the environment/view labels from step 11, including case. Skip existing objects and verify their associations. Collection names avoid reusing RHEL 9 collection IDs.
### DEV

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





### TEST

```bash
hammer activation-key create --organization "KUBINFRA" --name "AK_RHEL10_TEST" --unlimited-hosts \
  --description "RHEL 10 registration into TEST" \
  --content-view-environments "test/cv_rhel10"
hammer host-collection create --organization "KUBINFRA" --name "HC_RHEL10_TEST" --unlimited-hosts
hammer activation-key add-host-collection --organization "KUBINFRA" --name "AK_RHEL10_TEST" --host-collection "HC_RHEL10_TEST"
```

```bash
hammer activation-key product-content --organization "KUBINFRA" --name "AK_RHEL10_TEST" --content-access-mode-all true
hammer activation-key content-override --organization "KUBINFRA" --name "AK_RHEL10_TEST" \
  --content-label "rhel-10-for-x86_64-baseos-rpms" --value 1
hammer activation-key content-override --organization "KUBINFRA" --name "AK_RHEL10_TEST" \
  --content-label "rhel-10-for-x86_64-appstream-rpms" --value 1
hammer activation-key content-override --organization "KUBINFRA" --name "AK_RHEL10_TEST" \
  --content-label "satellite-client-6-for-rhel-10-x86_64-rpms" --value 1
hammer activation-key product-content --organization "KUBINFRA" --name "AK_RHEL10_TEST" --content-access-mode-env true
hammer activation-key info --organization "KUBINFRA" --name "AK_RHEL10_TEST"
```

### PROD

```bash
hammer activation-key create --organization "KUBINFRA" --name "AK_RHEL10_PROD" --unlimited-hosts \
  --description "RHEL 10 registration into PROD" \
  --content-view-environments "prod/cv_rhel10"
hammer host-collection create --organization "KUBINFRA" --name "HC_RHEL10_PROD" --unlimited-hosts
hammer activation-key add-host-collection --organization "KUBINFRA" --name "AK_RHEL10_PROD" --host-collection "HC_RHEL10_PROD"
```

```bash
hammer activation-key product-content --organization "KUBINFRA" --name "AK_RHEL10_PROD" --content-access-mode-all true
hammer activation-key content-override --organization "KUBINFRA" --name "AK_RHEL10_PROD" \
  --content-label "rhel-10-for-x86_64-baseos-rpms" --value 1
hammer activation-key content-override --organization "KUBINFRA" --name "AK_RHEL10_PROD" \
  --content-label "rhel-10-for-x86_64-appstream-rpms" --value 1
hammer activation-key content-override --organization "KUBINFRA" --name "AK_RHEL10_PROD" \
  --content-label "satellite-client-6-for-rhel-10-x86_64-rpms" --value 1
hammer activation-key product-content --organization "KUBINFRA" --name "AK_RHEL10_PROD" --content-access-mode-env true
hammer activation-key info --organization "KUBINFRA" --name "AK_RHEL10_PROD"
```

## 13. Generate registration commands on Satellite

**Satellite UI**

Go to **Hosts → Register Host**. Select KUBINFRA, Warsaw-Lab, the correct registration endpoint and one activation key from step 12. Under advanced settings enable remote execution setup, disable Insights and package updates, set token lifetime to one hour and leave insecure registration off. Choose **Generate** and copy the command privately. Generating it does not register the client.

**Procedure and commands**

Use only for new hosts. Confirm Warsaw-Lab in step 8. These commands enable remote execution setup, skip Insights and package updates, and keep TLS verification enabled. Install the trusted CA on the client first. Treat the generated one-hour token as a secret.
### DEV

```bash
hammer host-registration generate-command --organization "KUBINFRA" --location "Warsaw-Lab" \
  --activation-keys "AK_RHEL10_DEV" \
  --setup-remote-execution true --setup-insights false \
  --update-packages false --jwt-expiration 1 --insecure false
```

### TEST

```bash
hammer host-registration generate-command --organization "KUBINFRA" --location "Warsaw-Lab" \
  --activation-keys "AK_RHEL10_TEST" \
  --setup-remote-execution true --setup-insights false \
  --update-packages false --jwt-expiration 1 --insecure false
```

### PROD

```bash
hammer host-registration generate-command --organization "KUBINFRA" --location "Warsaw-Lab" \
  --activation-keys "AK_RHEL10_PROD" \
  --setup-remote-execution true --setup-insights false \
  --update-packages false --jwt-expiration 1 --insecure false
```

## 14. Register and verify the client

**Satellite UI**

For a new unmanaged system, the initial registration command still runs on that client. Then open **Hosts → All Hosts**, search its fully qualified name and check the last check-in and content assignment. Inspect **Content → Repository Sets** and **Hosts → Host Collections → matching collection → Hosts**. Confirm that the new host is present.

**Procedure and commands**

Run the generated command on the intended RHEL 10 host. Then check its identity and repository source.

```bash
cat /etc/redhat-release
subscription-manager identity
subscription-manager config --list | grep hostname
subscription-manager repos --list-enabled
dnf repolist -v
```

Verify all three labels below and check that the URLs point to the intended Satellite or Capsule environment. Investigate extra enabled repositories before patching.

```text
rhel-10-for-x86_64-baseos-rpms
rhel-10-for-x86_64-appstream-rpms
satellite-client-6-for-rhel-10-x86_64-rpms
```

On Satellite verify the host and collection membership.

```bash
hammer host list --organization "KUBINFRA"
hammer host-collection info --organization "KUBINFRA" --name "HC_RHEL10_DEV"
hammer host-collection info --organization "KUBINFRA" --name "HC_RHEL10_TEST"
hammer host-collection info --organization "KUBINFRA" --name "HC_RHEL10_PROD"
```


## 15. Monthly patching for CV_RHEL10

**Satellite UI**

Repeat the UI sync checks in steps 6–7. Open **Content → Content Views → CV_RHEL10 → Publish new version**. Enter the maintenance description and publish to Library. Use **Versions → Compare** before promotion. At each gate use the promotion procedure in step 11 for the new version and only the next environment. Pause between stages for installation and validation.

**Procedure and commands**

1. Confirm the target hosts and their assignments in step 8. Record the previous working version in each environment. Check scheduled publications and promotions to avoid duplicate releases.
2. Repeat steps 6–7. If a scheduled sync has already succeeded for all three repositories, verify its timestamp and proceed.
3. Publish once and identify the new version.


```bash
hammer content-view version list --organization "KUBINFRA" --content-view "CV_RHEL10"
hammer content-view publish --organization "KUBINFRA" --name "CV_RHEL10" \
  --description "RHEL 10 monthly security and maintenance updates"
hammer content-view version list --organization "KUBINFRA" --content-view "CV_RHEL10"
```

In **Content → Content Views → CV_RHEL10 → Versions**, select the previous and new versions and click **Compare**. Review added, removed and changed RPMs plus advisories. Record the approved version. A successful sync can produce no new updates.

**2.0 is an example.** Replace it throughout this cycle if the list shows another release. Promote that exact version at each stage. Do not republish between stages. For composite assignments follow step 16 instead of the direct promotions below.

### DEV pilot

Start with one representative DEV host.

```bash
hammer content-view version promote --organization "KUBINFRA" --content-view "CV_RHEL10" --version "2.0" --to-lifecycle-environment "DEV"
hammer content-view version list --organization "KUBINFRA" --content-view "CV_RHEL10"
```
Check that the version appears in the destination. If using a separate Capsule, verify its content sync. Complete steps 17–19 in this environment before continuing.

### TEST validation

Proceed after DEV health and functional checks pass.

```bash
hammer content-view version promote --organization "KUBINFRA" --content-view "CV_RHEL10" --version "2.0" --to-lifecycle-environment "TEST"
hammer content-view version list --organization "KUBINFRA" --content-view "CV_RHEL10"
```
Check that the version appears in the destination. If using a separate Capsule, verify its content sync. Complete steps 17–19 in this environment before continuing.

### PROD rollout

Proceed after TEST sign-off. Drain one redundant node at a time and maintain service quorum.

```bash
hammer content-view version promote --organization "KUBINFRA" --content-view "CV_RHEL10" --version "2.0" --to-lifecycle-environment "PROD"
hammer content-view version list --organization "KUBINFRA" --content-view "CV_RHEL10"
```
Check that the version appears in the destination. If using a separate Capsule, verify its content sync. Complete steps 17–19 in this environment before continuing.

## 16. Patch CCV_RHEL10 when Red Hat releases more packages

**Start here for an existing composite host.** Synchronization changes Library. Published versions remain fixed. A new RPM reaches a host only after it is included in the published component and composite, promoted to the host’s environment and made available through an enabled repository.

```mermaid
flowchart TD
 A["Red Hat adds RPMs"] --> B["Sync repositories 40, 41 and 42"]
 B --> C["Publish changed components"]
 C --> D["Check versions and publish CCV_RHEL10"]
 D --> E["Promote to DEV and refresh DNF"]
 E --> F{"Already installed?"}
 F -->|Yes| G["Upgrade installed RPM"]
 F -->|No| H["Install only if required"]
 G --> I["Validate and promote same release to TEST"]
 H --> I
 I --> J["Test, approve and patch PROD in batches"]
 style B fill:#bfdbfe,color:#111827
 style D fill:#e9d5ff,color:#111827
 style F fill:#fef08a,color:#111827
 style J fill:#fecaca,color:#111827
```

### 16.1 Record the baseline and synchronize

**Satellite UI** — In **Content → Content Views → CCV_RHEL10 → Versions**, note which version each environment uses. Open the published version to record its components. Check **Content → Sync Status** and run steps 6–7. In **Content → Products**, open the relevant repository and inspect its packages. Under **Content → Errata**, search by advisory ID. Confirm the latest package version, release and architecture. A higher total package count alone cannot identify an upgrade.

**Hammer on Satellite** — Check selected components and existing releases. Skip the sync commands if a successful scheduled run already contains the required RPMs.

```bash
hammer content-view component list --organization "KUBINFRA" --composite-content-view "CCV_RHEL10"
hammer content-view version list --organization "KUBINFRA" --content-view "CCV_RHEL10"
```

```bash
hammer repository synchronize --id 40
hammer repository synchronize --id 41
hammer repository synchronize --id 42
```

```bash
hammer repository info --id 40
hammer repository info --id 41
hammer repository info --id 42
```

Optional example for a BaseOS package. If the result is empty, confirm its source repository and search that repository instead.

```bash
hammer package list --organization "KUBINFRA" --repository-id 40 --search "name = openssl"
```

### 16.2 Publish the affected component

**Satellite UI** — Open **Content → Content Views → affected component → Repositories**. Confirm that the updated repository is included. Check filters, including errata cutoffs and package exclusions. Publish a new version and compare it with its predecessor under **Versions → Compare → Packages / Errata**. Verify the desired RPM is present.

**Hammer** — Run the example only if CV_RHEL10 is your actual component. If the composite has separate OS and Satellite Client components, use the names from step 16.1 and publish only those with approved changes.

```bash
hammer content-view info --organization "KUBINFRA" --name "CV_RHEL10"
hammer content-view publish --organization "KUBINFRA" --name "CV_RHEL10" \
  --description "Approved RHEL 10 RPM and advisory updates"
hammer content-view version list --organization "KUBINFRA" --content-view "CV_RHEL10"
```

**If Red Hat adds a new repository** rather than RPMs to an existing one, discover its set and enable the correct variant, sync it and add it under the intended component’s **Repositories** tab before publication. Review repository overrides for new keys and existing hosts separately. For new RPMs in repositories 40, 41 or 42, keep the current repository memberships and keys.

### 16.3 Check or update the component selection

**Satellite UI** — In **CCV_RHEL10 → Content views**, edit the version beside each changed component. For a fixed selection choose the approved release and save. For latest tracking, verify that the latest release is the approved one. Check unchanged components too.

**Hammer** — List the association rows. The ID in this list identifies a component’s membership in the composite. It is different from repository ID 40, component view ID and published version ID.

```bash
hammer content-view component list --organization "KUBINFRA" --composite-content-view "CCV_RHEL10"
hammer content-view component update --help
```

**Fixed selection only.** Replace COMPONENT_ASSOCIATION_ID with the numeric ID of the matching membership from the preceding list. The example assumes CV_RHEL10 version 2.0 was approved. Use the actual version. Skip this command for components already tracking the approved latest release.

```bash
hammer content-view component update --organization "KUBINFRA" \
  --composite-content-view "CCV_RHEL10" --id COMPONENT_ASSOCIATION_ID \
  --component-content-view "CV_RHEL10" --component-content-view-version "2.0"
```

```bash
hammer content-view component list --organization "KUBINFRA" --composite-content-view "CCV_RHEL10"
hammer content-view version list --organization "KUBINFRA" --content-view "CCV_RHEL10"
```

### 16.4 Publish and compare the composite

**Satellite UI** — Check **CCV_RHEL10 → Versions** for an automatically published version containing the approved combination. If absent, select **Publish new version**, review all components and publish. Compare the old and new composite packages and errata. Stop if expected changes are missing or unexpected updates appear.

**Hammer** — Run the publish command only if the required release does not exist.

```bash
hammer content-view publish --organization "KUBINFRA" --name "CCV_RHEL10" \
  --description "Approved RHEL 10 composite maintenance release"
hammer content-view version list --organization "KUBINFRA" --content-view "CCV_RHEL10"
```

Compare the composite versions. Use the actual **composite** version in place of example 2.0. Component and composite version numbers can differ.
### Promote to DEV

```bash
hammer content-view version promote --organization "KUBINFRA" \
  --content-view "CCV_RHEL10" --version "2.0" --to-lifecycle-environment "DEV"
```
Complete steps 17–19 on DEV hosts and confirm success before proceeding.

### Promote to TEST

```bash
hammer content-view version promote --organization "KUBINFRA" \
  --content-view "CCV_RHEL10" --version "2.0" --to-lifecycle-environment "TEST"
```
Complete steps 17–19 on TEST hosts and confirm success before proceeding.

### Promote to PROD

```bash
hammer content-view version promote --organization "KUBINFRA" \
  --content-view "CCV_RHEL10" --version "2.0" --to-lifecycle-environment "PROD"
```
Complete steps 17–19 on PROD hosts and confirm success before proceeding.

### 16.5 Worked rollout when more updates arrive during testing

The numbers below are illustrative. Assume the baseline is 1.0 in all environments and an updated openssl RPM has arrived. A separate client component, if present, can stay at its approved version.

| Event | Latest composite in Library | DEV | TEST | PROD |
|---|---|---|---|---|
| Red Hat releases updates and Satellite syncs | 1.0 | 1.0 | 1.0 | 1.0 |
| Publish component 2.0 only, manual composite mode | 1.0 | 1.0 | 1.0 | 1.0 |
| Publish composite 2.0 | 2.0 | 1.0 | 1.0 | 1.0 |
| Promote and patch DEV | 2.0 | 2.0 | 1.0 | 1.0 |
| More RPMs sync into Library during testing | 2.0 | 2.0 | 1.0 | 1.0 |
| Promote and patch TEST | 2.0 | 2.0 | 2.0 | 1.0 |
| Promote and patch PROD after approval | 2.0 | 2.0 | 2.0 | 2.0 |

**Keep the tested release fixed.** Later RPMs can wait for the next cycle. If a critical fix must be added immediately, publish another component and composite release and restart validation in DEV. If automation already published 3.0, you can still promote the approved 2.0. Confirm no automatic promotion is advancing environments unexpectedly.

### 16.6 Check what actually reached the client

After each promotion, wait for the content Capsule if one is used. On a pilot, complete step 17 first. Check the installed and offered versions separately.

```bash
subscription-manager refresh
dnf makecache --refresh
rpm -q openssl
dnf list --showduplicates openssl
dnf check-update openssl
```

**Case A — an installed package has a newer build.** For a targeted approved change, preview, review and then confirm the upgrade. For a full patch cycle use step 18 instead.

```bash
dnf upgrade --assumeno openssl
dnf upgrade openssl
rpm -q openssl
```

**Case B — a package is newly available and absent from the host.** The example uses tree for demonstration. A general upgrade does not automatically install every new package in a repository. New dependencies can be installed as part of an upgrade. If the application requires the package, verify its source, preview and install explicitly.

```bash
rpm -q tree
dnf info --available tree
dnf install --assumeno tree
dnf install tree
rpm -q tree
```

**Satellite UI** — Under **Hosts → All Hosts → pilot → Content → Packages**, locate the installed package and check available upgrades. Use the package update or install action where available. Alternatively use the command job from step 17 to preview, then submit **dnf upgrade -y openssl** or **dnf install -y tree** only for the approved case. Check **Monitor → Jobs** and run step 19 before continuing.

**If the package is missing**, trace it in order through the Library repository, published component, published composite, environment badge, Capsule, host repository and DNF cache. Check release locks, architecture and exclusions. A successful synchronization alone does not establish client eligibility.

## 17. Inspect each client before installation

**Satellite UI**

Open **Hosts → All Hosts → pilot → Content**. Review **Packages** and **Errata**. For live checks, select the pilot under **Hosts → All Hosts** and choose **Schedule Remote Job** or **Monitor → Jobs → Run Job**. Choose category **Commands** and template **Run Command - Script Default** if available. Enter one check below per job, review the exact target and submit. Inspect the host output under **Monitor → Jobs**. A preview or exit code 100 may appear as a failed job. Read the output before retrying.

**Procedure and commands**

Confirm a recoverable backup, maintenance window, console access and application health. Record the running kernel and failed units. Check free space in /boot and /var. Drain traffic where required.

```bash
hostname -f
uname -r
rpm -q kernel-core
df -h / /boot /var
systemctl --failed
subscription-manager release --show
dnf repolist --enabled
dnf clean expire-cache
dnf makecache --refresh
```


```bash
dnf check-update
```

DNF exit code **100** means updates are available, **0** means none and **1** indicates an error. Check advisories and preview the transaction.

```bash
dnf updateinfo summary
dnf updateinfo list --security
rpm -q openssl
dnf list --showduplicates openssl
dnf upgrade --assumeno
```

The preview intentionally declines the transaction. Stop if unexpected removals, repository sources or dependency conflicts appear.

## 18. Install updates using one method

**Satellite UI**

For a full update, use the remote command job from step 17 with **dnf upgrade --assumeno** first. After reviewing the output, submit **dnf upgrade -y** as a separate job in the maintenance window. For security-only updates use **dnf upgrade --security --assumeno** and then **dnf upgrade --security -y** instead. Remote jobs need elevated privileges and cannot answer interactive prompts. For selected advisories use method C below.

**Procedure and commands**

### A. Full approved update on the client

```bash
dnf upgrade
```

Review the summary and confirm interactively. All enabled repositories can contribute packages.

### B. Security-only maintenance on the client

```bash
dnf upgrade --security --assumeno
```


```bash
dnf upgrade --security
```

Use this instead of A when the approved scope is security updates. Dependencies can also change. Other updates may remain available.

### C. Satellite Remote Execution

1. Confirm Remote Execution connectivity with a harmless command such as **hostname** on the pilot.
2. In **Hosts → All Hosts**, select the host and open **Content → Errata**. Applicable advisories affect installed packages. Installable advisories are available through the assigned content.
3. Select approved installable advisories and choose **Apply via Remote Execution**. Review the target and schedule.
4. Follow **Monitor → Jobs** and inspect each host result. For batches, filter by the matching host collection and confirm individual targets. Applying selected errata may cover fewer packages than a full DNF upgrade.

## 19. Verify the transaction and reboot if required

**Satellite UI**

Open **Monitor → Jobs**, select the completed job and inspect each host’s output. Run the verification commands below as separate remote checks. If reboot is approved, use a reboot job template if configured or reboot from the host console. Wait for reconnection, rerun the kernel and service checks, then review the host’s refreshed **Content → Errata**. Verify application health outside Satellite as well.

**Procedure and commands**

```bash
dnf history list
dnf history info last
dnf check
rpm -q kernel-core
uname -r
dnf needs-restarting -r
```

Verify the transaction time and updated packages. If the restart command is unavailable, check for the providing plugin with **dnf provides "*/needs_restarting.py"** or install the approved dnf-plugins-core package. A reboot hint of 1 indicates a reboot is recommended when the plugin ran successfully. Review its output for errors. Boot into the updated kernel before declaring a kernel patch complete.

During the approved window, reboot a drained host when required.

```bash
systemctl reboot
```

Reconnect and verify.

```bash
uptime
uname -r
rpm -q kernel-core
systemctl --failed
journalctl -b -p err --no-pager
dnf check
dnf updateinfo list --security
dnf check-update
```

Compare the running kernel with the intended installed version. Check application login, a representative transaction, monitoring and cluster health. Restore traffic only after successful checks. Record any remaining advisories and reasons.

## 20. Troubleshooting and recovery

**Satellite UI**

Use **Monitor → Tasks** for content errors and **Monitor → Jobs** for per-host failures. Under **Content → Content Views → Versions**, compare the affected release with the previous working one. Use the VM or physical console for boot recovery if remote access is lost.

**Procedure and commands**

| Symptom | Action |
|---|---|
| No updates after sync | Compare versions, verify the host’s CV or CCV and environment, check Capsule sync and refresh DNF metadata. |
| Applicable errata but none installable | Review publication, promotion, filters, repository overrides and release locks. |
| Missing repository on an existing host | Run subscription-manager refresh and inspect subscription-manager repos --list. Check the host’s own content overrides. Activation key edits apply to future registrations. |
| TLS error | Check time, DNS, CA trust and the Satellite or Capsule hostname. Keep verification enabled. |
| DNF dependency error | Review enabled sources and excludes. Resolve the cause before retrying. Avoid blindly accepting package removals. |
| A task fails | Inspect Monitor → Tasks for synchronization or publication and Monitor → Jobs for Remote Execution. |

**If validation fails**, stop promotion and further batches. Remove the affected node from traffic, save logs and transaction details, and check service dependencies. For a kernel regression, use console access to select a known working installed kernel in GRUB and verify with uname -r. For wider failures use the tested backup or rebuild procedure, including application data recovery where needed.

Returning an environment to an earlier Content View changes available packages. It does not undo installed RPMs. Avoid blanket DNF history rollback for core system packages. Validate recovery on the pilot before resuming.

### Maintenance record

| Record | Value to capture |
|---|---|
| Release | Sync timestamps, CV or CCV name, previous and approved versions |
| Scope | Environment, hostnames, excluded hosts, change approval |
| Installation | DNF transaction or Satellite job ID, RPM changes, advisory IDs |
| Result | Kernel before and after, reboot, health checks, exceptions, sign-off |

## Red Hat references

- [Hammer component add, list and update options](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/hammer_reference/hammer-content-view-component)

- [Satellite 6.18 Managing content](https://docs.redhat.com/en/documentation/red_hat_satellite/6.18/html/managing_content/)
- [Satellite 6.18 Hammer reference](https://docs.redhat.com/en/documentation/red_hat_satellite/6.18/html/hammer_reference/)
- [Patching hosts through errata](https://docs.redhat.com/en/documentation/red_hat_satellite/6.18/html/managing_hosts/patching-hosts-through-errata)
- [RHEL 10 risk reduction and recovery operations](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/risk_reduction_and_recovery_operations/)

The examples use the supplied KUBINFRA inventory and Hammer command style. Confirm version-specific options with the installed Hammer help. No live changes were performed.

