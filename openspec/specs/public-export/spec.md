# Public Export

## Purpose

The public `homelab.html` export lets people share their homelab online. It must
leave out what they marked Private and remove common network details. Automatic
cleaning can't catch everything, so people still need to review the file.

## Requirements

### Requirement: Private items are left out
The public export SHALL leave out entries marked Private, individual service and
storage rows marked Private, and Notes marked Private. Private data MUST NOT be
anywhere in the file, including its source.

#### Scenario: One private service
- **WHEN** a server that isn't Private has a service row `Vault` marked Private
- **THEN** the server is in the exported file and `Vault` is not in its source

#### Scenario: Everything is private
- **WHEN** every entry is marked Private
- **THEN** no file is exported and the app says why

### Requirement: Network details are removed
The public export SHALL leave out the IP address and location fields, service
ports and URLs, and created and updated times. From the other text fields, except
tags and drive sizes, it SHALL remove web addresses, IP addresses, MAC addresses,
port numbers written as `port 8080` or `:8080`, and local hostnames such as
`nas.lan`.

#### Scenario: Address typed into Notes
- **WHEN** public Notes say `Reach it at 10.0.0.5 or nas.lan`
- **THEN** neither `10.0.0.5` nor `nas.lan` is in the exported file

### Requirement: The exported page is read-only and self-contained
The exported page SHALL work as a single file with no external requests, and SHALL
offer searching, filtering, the topology view and entry details, with no way to
add, edit, delete, import or export entries.

#### Scenario: Opened without internet
- **WHEN** someone opens `homelab.html` on a computer with no internet
- **THEN** the page and its fonts display and search works
