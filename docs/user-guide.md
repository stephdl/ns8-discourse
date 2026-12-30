# User guide

**English** · [Français](fr/user-guide.md) · [Español](es/user-guide.md) · [Italiano](it/user-guide.md) · [Deutsch](de/user-guide.md)

This guide is for the members of the forum. Your administrator gives you the address, like
`https://forum.example.org/`, and tells you how to log in.

## Sign up or log in

```mermaid
flowchart TD
    A["Open the forum"] --> B{"How do you log in?"}
    B -- "company account" --> C["Log in with OpenID Connect<br/>or the name your administrator gave it"]
    C --> D["Your provider asks your password"]
    D --> E["Back on the forum, account ready"]
    B -- "forum account" --> F["Sign Up: name, email, password"]
    F --> G["Click the link in the email"]
    G --> E
```

**With your company account.** When your administrator turned it on, the login page shows a
button for it. Click it, then log in on the page of your company. Your forum account is created at
your first login, with the name and email of your company account. You do not need to confirm
anything.

**With a forum account.** Click **Sign Up**, then give your email, a user name and a password.
The forum sends you an email: click its link to activate the account. Your administrator may also
invite you, or approve your account before you can post.

Forgot your forum password? Click **Log In**, then **I forgot my password**. The forum sends you a
link by email. With a company account, change the password with your company instead.

## Your profile

Click your avatar at the top right, then **Preferences**. There you set your name, your avatar,
the language of the forum and how often you get emails.

With a company account, your name and email come from your company.

## Topics and replies

A topic is a conversation. It belongs to a category.

- To start one, click **New Topic**, give it a title and a category, then write and post.
- To answer, click **Reply** under a post. Use **Quote** to cite a part of it.
- To follow a topic or a category, use the bell button. **Watching** sends you every new post,
  **Tracking** counts them, **Muted** hides them.

You can attach pictures and files by dragging them into the editor. Your administrator sets which
kinds of files and which size the forum accepts.

## Notifications and email

The bell on your avatar shows your notifications: replies to you, mentions with `@your-name`,
likes and private messages.

The forum sends you an email when you are away and someone replies to you, mentions you or sends
you a message. It can also send a summary of the popular topics. Change both in **Preferences >
Emails**.

The emails come from the sender address chosen by your administrator, like
`noreply@forum.example.org`. Do not reply to them: answer on the forum. Reply by email is not set
up on this forum.

## Language

The forum opens in the language chosen by your administrator. Change it in **Preferences >
Interface**.
