Written By Aryan Giri

# Who's Home? - Advent of Cyber 2026

**Room:** [Who's Home?](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91)  
**Task:** The Uninvited Guest

McSkidy isn't alone in Wareville. In this investigation, our job is to review local user accounts, identify suspicious activity, and find the account that shouldn't be there.

I'm jumping straight to Task 6 because the earlier tasks mainly cover basic computer information, such as the operating system and how to connect to the lab.

## The Uninvited Guest

The objective is to identify the suspicious account by checking local users, administrator group membership, account-creation events, login activity, and the information available on the workstation.

### 1. Review the local user accounts

First, open **Local Users and Groups** from the desktop and select the **Users** folder.

<img width="954" height="489" alt="Screenshot 2026-12-02 100308" src="https://github.com/user-attachments/assets/9e96d5d0-658c-4333-98ea-f12049c07434" />


Most accounts have a description explaining their purpose. However, two accounts stand out because they have no description:

- `betti_user`
- `buzz`

An account without a description is not automatically malicious, but it gives us a reason to investigate further. Both accounts are now on my list of suspects.

### 2. Check the Administrators group

Next, open **Groups**, double-click **Administrators**, and review its members.

<img width="593" height="438" alt="Screenshot 2026-12-02 100333" src="https://github.com/user-attachments/assets/742e3a52-38a0-4b09-a69c-dd58467b75db" />


The built-in `Administrator` account is expected to have administrative privileges. `McSkidy_Admin` also makes sense because McSkidy is the SOC Lead and needs the appropriate access for investigations. `vihari` is also an administrator, which is reasonable because Vihari is the IT Lead.

However, `betti_user` is also a member of the Administrators group.

That is a much stronger reason to investigate this account. We still need more evidence before drawing a conclusion, so let's check the Windows Security logs.

### 3. Find recently created accounts

Open **Event Viewer** from the desktop. The Security log should be available by default.

Select **Filter Current Log...**, enter `4720` in the **Event ID** field, and click **OK**. Event ID `4720` records the creation of a user account.

<img width="680" height="514" alt="Screenshot 2026-12-02 100454" src="https://github.com/user-attachments/assets/5e9c427e-a9c3-4bd9-b44f-b99d76a6fd3c" />


Review the account-creation events and check the details pane to identify which account created each new account.

<img width="454" height="370" alt="Screenshot 2026-12-02 100514" src="https://github.com/user-attachments/assets/5e9a2a30-1d82-460c-8fab-81dd19835be4" />


The first event shows that `vihari` created the `buzz` and `holly` accounts. I have some suspicion about `buzz`, but Vihari is the IT Lead, so creating accounts could be part of her responsibilities. I'll keep investigating rather than assume it is malicious.

<img width="659" height="472" alt="Screenshot 2026-12-02 100505" src="https://github.com/user-attachments/assets/d653bfab-08c0-4eae-a30e-a49996305440" />


Another event shows that the `Administrator` account created `betti_user`.

This raises more questions. Why was the account created without a description? Why does it have administrator privileges? The event tells us which account created it, but it does not explain the reason. `betti_user` is now my main suspect.

### 4. Review login activity

Now filter the Security log again, this time using Event ID `4624`. This event records successful logons.

Wareville was emptied at **18:00 on 30 November**, and McSkidy logged in at **08:00 on 1 December**. Therefore, we need to pay particular attention to successful logons during that interval.

<img width="895" height="437" alt="image" src="https://github.com/user-attachments/assets/217ea643-97ae-41f6-b169-a91ad517e68b" />


There are several logon events to review, including McSkidy's own login and activity from service accounts.

For example, `svc_backup` appears to be associated with the backup process. The workstation notes later confirm that backups run every night at 02:00. Service accounts can be misused, but I don't have enough evidence here to conclude that `svc_backup` was compromised.

One event catches my attention: `betti_user` logged in at **03:12 on 1 December**, while Wareville was supposed to be empty.

<img width="704" height="342" alt="Screenshot 2026-12-02 100812" src="https://github.com/user-attachments/assets/ce9c45ac-0fba-428d-904b-685b7a484d02" />

The account already has unexplained administrator privileges. Now we also have an unexplained login during the night. I need some context before deciding whether the other accounts are legitimate.

### 5. Check the Notice Board and Mail

Open **Notice Board** and **Mail** from the desktop. These sources may explain why the accounts were created or why they were active.

<img width="1119" height="596" alt="Screenshot 2026-12-02 101204" src="https://github.com/user-attachments/assets/d16214e1-7f41-475a-a670-5fdc53c41c25" />


The Notice Board provides useful context:

- `buzz` is a new intern, which explains why Vihari created the account.
- The backup process runs every night at 02:00, which explains the `svc_backup` activity.
- `holly` is away until 2 January.
- There is also a note about a Secret Santa, but it does not provide a clear explanation for `betti_user`.

This clears up some of my earlier doubts. `buzz` has a legitimate reason to exist, and the backup activity has an explanation too.

I also checked the Mail application.

<img width="1128" height="657" alt="Screenshot 2026-12-02 101348" src="https://github.com/user-attachments/assets/694f39dd-9263-4463-9638-6a891f032cb0" />


The emails include a congratulatory message for Vihari being named Employee of the Month, a phishing-related email, and other routine messages. I couldn't find a legitimate explanation for the creation or activity of `betti_user`.

At this point, the evidence against `betti_user` is stronger than the evidence against the other accounts.

### 6. Disable the suspicious account

Return to **Local Users and Groups**, open the `betti_user` account, and select the **General** tab.

Tick **Account is disabled**, then click **Apply**.

<img width="1038" height="720" alt="Screenshot 2026-12-02 101410" src="https://github.com/user-attachments/assets/7c4d9836-2c57-4589-8cf7-60cc34e69977" />

The account is now disabled.

<img width="1051" height="524" alt="Screenshot 2026-12-02 101420" src="https://github.com/user-attachments/assets/b4a8c770-dac3-4c0c-9fc6-0b430533f147" />


The lab confirms that this is the correct account, and the flag is revealed.

## Investigation notes

The evidence that led me to `betti_user` was:

1. The account had no description explaining its purpose.
2. It was a member of the local **Administrators** group.
3. The `Administrator` account created it, but the available evidence did not explain why.
4. It successfully logged in at **03:12 on 1 December**, during the period when Wareville was supposed to be empty.
5. The Notice Board and Mail did not provide a legitimate explanation for the account.

The other suspicious-looking activity had context: `buzz` belonged to a new intern, while `svc_backup` was associated with the scheduled backup process.

## A note about Windows editions

The **Local Users and Groups** management console (`lusrmgr.msc`) is generally available on Windows Pro, Enterprise, and Education editions, but not Windows Home.

On Windows Home, local accounts can be managed through **Settings** or **Control Panel > User Accounts**. However, those interfaces do not provide the same Local Users and Groups console or all of its group-management features.

## Questions the investigation leaves open

The lab identifies the unwanted account, but it does not establish how or why it was created with administrator privileges.

Some possibilities worth investigating in a real environment would include:

- Did someone misuse or compromise the Administrator account?
- Was the account created through social engineering?
- Did someone with legitimate administrative access create it for an approved purpose, after which it was misused?
- Was there unauthorized physical access to the workstation?

These are hypotheses, not conclusions supported by the evidence in this task. A real investigation would need additional evidence, such as a broader review of logon records, account-management events, endpoint activity, and the administrator's access history.

That's it for this room. The suspicious account has been identified and disabled.
