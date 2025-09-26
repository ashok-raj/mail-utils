# Multi-Account Procmail Setup

Guide for setting up procmail filters for multiple email accounts with different mutt configurations.

## Overview

This setup allows you to have separate procmail filtering rules for different email accounts, each with their own mutt configuration.

## Directory Structure

```
~/mail/
├── chennaimasala/
│   ├── inbox/
│   ├── invoices/
│   ├── quickbooks/
│   └── procmail.log
├── personal/
│   ├── inbox/
│   ├── newsletters/
│   └── procmail.log
└── work/
    ├── inbox/
    ├── projects/
    └── procmail.log
```

## 1. Create Separate Procmail Configurations

### ~/.procmailrc-chennaimasala
```bash
# Procmail config for sumathi@chennaimasala.net
PATH=/bin:/usr/bin:/usr/local/bin
MAILDIR=$HOME/mail/chennaimasala
DEFAULT=$MAILDIR/inbox
LOGFILE=$MAILDIR/procmail.log

# Create directories if they don't exist
:0
* ^$
/dev/null

# Filter: MOTHER INDIA invoices
:0
* ^From:.*MOTHER INDIA
* ^Subject:.*Invoice
$MAILDIR/invoices/

# Filter: QuickBooks notifications
:0
* ^From:.*notification\.intuit\.com
$MAILDIR/quickbooks/

# Filter: All other QuickBooks emails
:0
* ^From:.*intuit\.com
$MAILDIR/quickbooks/

# Default: Everything else goes to inbox
```

### ~/.procmailrc-personal
```bash
# Procmail config for personal email
PATH=/bin:/usr/bin:/usr/local/bin
MAILDIR=$HOME/mail/personal
DEFAULT=$MAILDIR/inbox
LOGFILE=$MAILDIR/procmail.log

# Filter: Newsletters and promotions
:0
* ^Subject:.*(newsletter|unsubscribe|promotion)
$MAILDIR/newsletters/

# Filter: Social media notifications
:0
* ^From:.*(facebook|twitter|linkedin|instagram)
$MAILDIR/social/

# Filter: Shopping receipts
:0
* ^Subject:.*(receipt|order|purchase)
$MAILDIR/shopping/

# Default: Everything else goes to inbox
```

### ~/.procmailrc-work
```bash
# Procmail config for work email
PATH=/bin:/usr/bin:/usr/local/bin
MAILDIR=$HOME/mail/work
DEFAULT=$MAILDIR/inbox
LOGFILE=$MAILDIR/procmail.log

# Filter: Project-related emails
:0
* ^Subject:.*\[PROJECT\]
$MAILDIR/projects/

# Filter: Meeting invitations
:0
* ^Content-Type:.*calendar
$MAILDIR/meetings/

# Filter: HR and admin
:0
* ^From:.*@hr\.company\.com
$MAILDIR/hr/

# Default: Everything else goes to inbox
```

## 2. Create Mail Directories

```bash
# Create directory structure
mkdir -p ~/mail/{chennaimasala,personal,work}/{inbox,sent,drafts}
mkdir -p ~/mail/chennaimasala/{invoices,quickbooks}
mkdir -p ~/mail/personal/{newsletters,social,shopping}
mkdir -p ~/mail/work/{projects,meetings,hr}
```

## 3. Mutt Configurations

### ~/.mutt/muttrc-chennaimasala
```bash
# Mutt config for ChennaiMasala business email
set realname="Sumathi"
set from="sumathi@chennaimasala.net"
set folder="~/mail/chennaimasala"
set spoolfile="+inbox"
set record="+sent"
set postponed="+drafts"
set mbox_type=Maildir

# Mailboxes to monitor
mailboxes +inbox +invoices +quickbooks

# Account-specific settings
set smtp_url="smtp://mail.chennaimasala.net:587"
set smtp_pass="your_password"
```

### ~/.mutt/muttrc-personal
```bash
# Mutt config for personal email
set realname="Your Name"
set from="you@personal.com"
set folder="~/mail/personal"
set spoolfile="+inbox"
set record="+sent"
set postponed="+drafts"
set mbox_type=Maildir

# Mailboxes to monitor
mailboxes +inbox +newsletters +social +shopping

# Account-specific settings
set smtp_url="smtp://smtp.gmail.com:587"
set smtp_pass="your_password"
```

## 4. Shell Aliases

Add to your `~/.bashrc` or `~/.zshrc`:

```bash
# Mutt aliases for different accounts
alias mutt-cm='mutt -F ~/.mutt/muttrc-chennaimasala'
alias mutt-personal='mutt -F ~/.mutt/muttrc-personal'
alias mutt-work='mutt -F ~/.mutt/muttrc-work'

# Quick mail directory access
alias cdmail='cd ~/mail'
alias cdcm='cd ~/mail/chennaimasala'
alias cdpersonal='cd ~/mail/personal'
```

## 5. Integration Methods

### Option A: Fetchmail Integration
In `~/.fetchmailrc`:
```bash
poll mail.chennaimasala.net
    protocol IMAP
    user "sumathi@chennaimasala.net"
    password "your_password"
    mda "/usr/bin/procmail ~/.procmailrc-chennaimasala"

poll imap.gmail.com
    protocol IMAP
    user "you@personal.com"
    password "your_password"
    mda "/usr/bin/procmail ~/.procmailrc-personal"
```

### Option B: Main Procmail with Account Detection
In `~/.procmailrc`:
```bash
# Route to appropriate config based on delivery address
:0
* ^Delivered-To: sumathi@chennaimasala\.net
{
    INCLUDERC=$HOME/.procmailrc-chennaimasala
}

:0
* ^Delivered-To: you@personal\.com
{
    INCLUDERC=$HOME/.procmailrc-personal
}

:0
* ^Delivered-To: you@work\.com
{
    INCLUDERC=$HOME/.procmailrc-work
}
```

## 6. Useful Macros

Add to your mutt configs for enhanced functionality:

```bash
# Macro to search for MOTHER INDIA emails and save attachments (for CM account)
macro index,pager \em "<limit>~f \"MOTHER INDIA\"<enter><tag-pattern>~A<enter><tag-prefix><view-attachments>" "Search MOTHER INDIA emails"

# Macro to quickly switch between mailboxes
macro index \c1 "<change-folder>=inbox<enter>" "Go to inbox"
macro index \c2 "<change-folder>=invoices<enter>" "Go to invoices"
macro index \c3 "<change-folder>=quickbooks<enter>" "Go to quickbooks"
```

## 7. Testing

Test your setup:
```bash
# Test procmail config
procmail -m ~/.procmailrc-chennaimasala < test_email.txt

# Check logs
tail -f ~/mail/chennaimasala/procmail.log

# Test mutt
mutt-cm
```

## 8. Maintenance

- Monitor procmail logs regularly: `tail -f ~/mail/*/procmail.log`
- Update filters as needed based on email patterns
- Backup your configurations: `tar -czf mail-configs.tar.gz ~/.procmailrc* ~/.mutt/`