# Active Directory home lab

> **Status: archived.** This is a finished learning lab from October 2025. It holds notes and screenshots only, there are no scripts, and nothing here is maintained or running.

A small Windows domain built by hand in Oracle VirtualBox, to move from theory to practice: a Windows Server 2022 domain controller, a Windows 11 client that joined the domain, and a shared folder that both machines can open.

[![Archived home lab: one computer runs two VirtualBox machines. DC01 with Windows Server 2022 holds Active Directory, DNS, the organizational units and the SalesData share. The Windows 11 client WSK01 is a domain member and opens the share as drive S. Below, five finished steps, with Group Policy as a later idea.](https://cdn.jsdelivr.net/gh/JadenRazo/initializing-ad@6e742b010b5cd501f8c6252a2651d27ea5692814/docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

## At a glance

| Part | What it is |
| --- | --- |
| `DC01` | Windows Server 2022 virtual machine with Active Directory Domain Services and DNS (2 processors, 2 GB memory, 50 GB disk) |
| `WSK01` | Windows 11 Enterprise evaluation virtual machine, a member of the domain |
| `mylab.local` | The lab domain, in its own new forest |
| `_Users`, `_Groups`, `_Computers` | Organizational units. `_Users` holds `Sales` and `IT` |
| `SalesData` | A folder on `DC01`, shared to the client as drive `S:` |

## What you need

- **Virtualization:** [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- **Server:** [Windows Server 2022](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022) evaluation ISO
- **Client:** [Windows 11 Enterprise](https://www.microsoft.com/en-us/evalcenter/download-windows-11-enterprise) evaluation ISO

## What was done

1. Created both virtual machines from the ISO files.
2. Set the machine names, the hardware and the network adapters.
3. Started the machines with secure passwords, on a network kept apart for the lab.
4. Created an Active Directory forest and a domain, and turned on Active Directory Domain Services and DNS.
5. Set up organizational units, users and security groups, to practise bringing new people into a company.
6. Joined the client to the domain and set up file sharing.

## Screenshots

**Both virtual machines in VirtualBox**, with the settings of `DC01`.

![VirtualBox Manager with WSK01 and DC01 running and the settings of DC01](https://i.imgur.com/W6HHmLe.png)

**The two server roles.** Active Directory Domain Services and DNS on the Server Manager dashboard.

![Server Manager dashboard with the AD DS and DNS roles](https://i.imgur.com/0paIYE5.png)

**Organizational units** in the `mylab.local` domain.

![Active Directory Users and Computers with the organizational units _Computers, _Groups and _Users, and Sales and IT inside _Users](https://i.imgur.com/xqg5QGX.png)

**A user account** in the `IT` unit.

![Active Directory Users and Computers with one user in the IT unit](https://i.imgur.com/u2D6RfI.png)

**The client is a domain member**, so people can sign in with an account from the domain controller.

![Windows 11 computer name window that shows membership of the mylab.local domain](https://i.imgur.com/Wh4SFFI.png)

**The file test.** The same text file in the `SalesData` share, open on the client (left) and on the server (right).

![The same test file open on WSK01 through drive S and on DC01](https://i.imgur.com/x3eJ5z1.png)

## Known limits

- **Group Policy** was the planned next step. The notes and screenshots do not show any policy.
- The security groups are named in the notes, but no screenshot shows them.
- The notes say the network was isolated. The first screenshot shows network adapter 1 of `DC01` set to NAT, and the notes do not record how the two machines reached each other. Choose and check the network mode yourself if you rebuild this.
- One domain controller and evaluation licences are fine for practice, not for real use.
