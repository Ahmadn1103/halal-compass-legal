---
title: Halal Compass privacy policy
permalink: /privacy/
---

**Last updated:** December 18, 2026

This policy covers two apps run by **Hub Mart LLC** ("Hub Mart", "we", "us"):

- **Halal Compass**, for customers.
- **Halal Compass Business**, for shop owners and the Hub Mart team.

It says what information the apps use, why, where it goes, how long we keep it, and how to delete
it.

## 1. The short version

- You do not need an account to use Halal Compass.
- We do not show ads.
- We do not track you across other companies' apps or websites.
- We do not sell your information.
- We use information only to run the apps:
  - to find places near you;
  - to answer your questions;
  - to take your orders;
  - to tell you about your orders, if you allow notifications.

## 2. Your location (customer app)

- **When it is used.** If you allow location access, the app uses your location while you are using
  it. It finds halal shops, restaurants and masjids near you and shows how far away they are. You
  can say no and choose an area instead.
- **On your phone.** Your location is kept only in the app's memory while it runs. It is not saved
  on your phone.
- **Sent for searches.** A rounded position, to 4 decimal places (about 11 metres), is sent to our
  database to search for nearby places.
- **Sent to Halimah's server.** The same rounded position goes to Halimah's server when you ask
  about places near you, so it can search our listings.
- **Not stored, not sent to the AI.** We do not store your location on our servers. It is not sent
  to the AI company that writes Halimah's answers.
- **Prayer times** are worked out on your phone.

## 3. Halimah's AI permission (customer app)

- **Asked first.** Before your first question to Halimah, typed or spoken, the app shows a one-time
  notice saying which companies receive what: your question goes to Anthropic, and voice recordings
  and read-aloud replies go to ElevenLabs.
- **Nothing is sent until you agree.** If you choose "Not now", nothing is sent, and the notice
  comes back next time.
- **Turning it off.** You can turn the permission off later in the app's **Settings**. After that,
  nothing more is sent to Anthropic or ElevenLabs until you agree again.

## 4. Asking by voice (customer app)

- **The microphone** is used only while you are asking Halimah a question by voice. It never
  records in the background.
- **Turning speech into text.** Your recording is sent through our server to **ElevenLabs**, which
  turns it into text. A recording can be up to 60 seconds long.
- **What our servers keep.** Nothing: neither the recording nor the text.
- **What ElevenLabs keeps.** ElevenLabs processes the recording under its terms with us and its
  privacy policy.
- **On your phone.** The phone deletes its copy of the recording once it has been sent.
- **Replies read aloud.** Halimah's replies are read aloud unless you turn this off. The text of the
  reply is sent to ElevenLabs to make the audio. The audio is played and then deleted from the
  phone. If that fails, your phone's own voice reads the reply, on the phone.

## 5. Questions to Halimah (customer app)

- **What is sent.** To write an answer, these go to **Anthropic** (the maker of Claude):
  - your question;
  - up to six earlier messages from the same chat;
  - the app's language;
  - today's date;
  - the listings that match (names, addresses, what they sell, halal details and distance).
- **Your location is not sent to Anthropic.**
- **What we keep.** We do not store your questions or Halimah's answers. The chat is cleared when
  the app closes, and by **Delete my data**.

## 6. Orders and your anonymous ID (customer app)

**Your anonymous ID**

- The first time you place an order or report a problem, the app creates a random **anonymous ID**
  for you. Nothing is created just by opening the app.
- The ID is kept on your phone, so your orders stay yours after the app restarts.
- We never ask for your name, email address or phone number.

**What each order stores**

- the shop;
- the item, quantity and price;
- whether you pay now or at pickup;
- the order status and its times;
- whether it came from the app or from Halimah;
- for online payments, Stripe's payment reference numbers.

**Who sees your orders**

- The shop sees your order and its number. It does not see who you are.
- The Hub Mart team can see orders to help with problems.

**Problem reports**

- If you report a problem with an order, what you write is saved with that order.
- The shop and the Hub Mart team can read it.

## 7. Payments

- **Pay now** takes you to **Stripe**, in one of two ways:
  - Stripe's secure payment page; or
  - Stripe's payment form inside the app (the Payment Sheet).
- Either way, you type your card details into Stripe's own form, and they go straight to Stripe.
  They never pass through our servers.
- **Card scanning.** Stripe's in-app form can scan your card with the camera, only if you choose
  to. The camera is not used for anything else, and we never receive the image.
- We receive only:
  - whether the payment went through;
  - Stripe's reference numbers for the payment and any refund.
- Stripe may ask for your email address. That is covered by Stripe's privacy policy.
- **Pay at pickup** involves no online payment.

## 8. Notifications

- If you allow notifications, the app saves your phone's **push token** (an address for sending
  notifications to this app on this phone).
- **Customer app.** The token is saved with your anonymous ID, so we can tell you about your order:
  for example, that it is ready, that a refund is decided, or that the shop cancelled it.
- **Business app.** The token is saved with the owner's account, so the shop hears about new
  orders and reports.
- We also save which app the token belongs to and whether the phone runs iOS or Android.
- **How they are sent.** Through **Expo**'s push service, then Apple or Google.
- **What a notification says.** The order number and the order's status. When a shop cancels an
  order, it can also include the shop's short reason. It never includes the text of a problem
  report.
- **When a token is removed.** When you sign out of the business app, or when you delete your data
  or account.

## 9. Shop owners and the Hub Mart team (business app)

**Your login**

- Hub Mart creates owner logins with a temporary password. The owner changes it at first sign-in.
- After that, you sign in with your email address or phone number (whichever Hub Mart set up) and
  your own password. We never text you codes. Passwords are stored by our sign-in provider
  (Supabase), never in readable form.

**What we keep about you**

- your email address or phone number (your login);
- which shops you can manage, and whether you are a Hub Mart admin;
- the push token of each phone you are signed in on.

**Who can see owner logins**

- Hub Mart admins can see the email address or phone number each shop's owners sign in with.

**Your shop's photos and listing**

- **Photos.** When you choose a photo for a menu item, your shop cover, your logo or your **halal
  certificate**, the app picks it from your photo library. It makes the photo smaller and re-saves
  it as a new image. The photo is stored in a **public** folder, because the customer app shows it
  to everyone.
- **The business app never uses the camera.**
- **Shown to customers.** Your menu, stock, opening status, halal details and certificate, and
  events.

## 10. Crash reports

- If crash reporting is turned on in the app and either app crashes or hits an error, a crash
  report is sent to **Sentry**. It holds:
  - the error;
  - the steps in the app just before it;
  - the app version;
  - the phone model and its system version.
- Before a report leaves the phone, the app removes anything that looks like an email address, a
  phone number or an exact map position.
- It never adds your name, email, account or IP address.

## 11. Who handles your information

We use these companies to run the apps. Each of them may use your information only to provide its
service to us, under terms that protect it at least as well as this policy, and not for
advertising.

| Company | What it does for us |
| --- | --- |
| Supabase | Our database, sign-in, photo storage and server functions |
| Anthropic | Writes Halimah's answers |
| ElevenLabs | Turns voice into text, and replies into speech |
| Stripe | Takes online payments and refunds |
| Expo, Apple, Google | Deliver notifications |
| Sentry | Receives crash reports |

**Business addresses.** When the Hub Mart team adds a business, the business address they type is
sent to the US Census Bureau's address service to find it on the map. No customer information is
sent.

**Stopping misuse.** Our servers count requests to Halimah and to the voice features, so nobody can
overload them. They count with a scrambled code made from your internet address or anonymous ID:
the address or ID itself is never stored. The counts are deleted after about two days.

**What we never do.** We do not sell information, share it for advertising, or let others track
you.

## 12. How long we keep information

| Information | How long we keep it |
| --- | --- |
| Orders and problem reports | Kept as the shop's business records. After you delete your data, they no longer point to you. |
| Your anonymous ID | Until you use **Delete my data** |
| Halimah's AI permission and your chat | The chat until the app closes; the permission until you turn it off or use **Delete my data** |
| An owner's login | Until the owner uses **Delete account**, or Hub Mart removes it |
| Push tokens | Until you sign out, delete your data or account, or the token stops working |
| Request counts | About two days |
| Crash reports | Up to 90 days, then Sentry deletes them |

## 13. Changing your mind

- **Location and notifications.** You can turn them off at any time in your phone's **Settings**.
- **Halimah's AI permission.** You can turn it off in the app's **Settings**. After that, nothing
  more is sent to Anthropic or ElevenLabs until you agree again.
- **Other choices.** You can choose an area instead of sharing your location, and type instead of
  speaking.

## 14. Deleting your data

### Customer app

Go to **Settings → Delete my data**. The app then:

1. Deletes your anonymous ID from our servers, with its link to your orders and problem reports.
2. Deletes your notification tokens.
3. Clears everything the app saved on your phone:
   - your language and appearance choices;
   - your sign-in;
   - Halimah's AI permission and your chat;
   - your location choice.

The app then starts fresh, as if newly installed.

Shops keep their record of past orders, with nothing in it that points to you.

### Business app

Go to **Account → Delete account**. This deletes:

- your login;
- your access to every shop and to Hub Mart;
- your notification tokens;
- your email address or phone number from the list of invited owners or admins.

Your shop keeps its menu, photos, events and past orders.

The last Hub Mart admin cannot delete their account until another admin has been added.

### Without the app

Email **hubmartllc@gmail.com** with your order number (or, for a business account, from the address
on the account), and we will delete your data.

## 15. Children

Halal Compass is not meant for children under 13. We do not knowingly collect information from
children.

## 16. Changes

If we change this policy, we will update the date at the top. If the change is significant, we
will also say so in the app.

## 17. Contact

Halal Compass and Halal Compass Business are run by Hub Mart LLC.

**Hub Mart LLC**
**hubmartllc@gmail.com**
