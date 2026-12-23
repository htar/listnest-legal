# ListNest Privacy Policy

_Effective date: December 23, 2026_

ListNest ("we", "us") is a shared shopping-list app with a home pantry and
recipe ideas. This policy explains what data the app collects, why, who
receives it, and how you can delete it. Some features described here may not
be in the version you have installed yet.

## Data we collect

| Data                                                                                                                                                                                      | Why                                                                                           | Where it is stored                                                                        |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Email address, and your name if your Google/Apple account provides one. You can also start as a guest, without either                                                                     | To create your account, sign you in, and let others share lists with you by email             | Google Firebase Authentication and Cloud Firestore                                        |
| An account ID created for you, including for guests                                                                                                                                       | To keep your data with your account and to recognize the same user in usage and crash reports | Google Firebase                                                                           |
| Your lists and items (titles, names, quantities, notes, prices, budget, checked state), who added an item, who a list is shared with, and the "going shopping" status you choose to share | To provide the app's core function and sync it between you and the people you share with      | Google Cloud Firestore                                                                    |
| Your pantry: product names, categories, quantities, units, best-before dates, and who last changed a product in a shared pantry                                                           | To show what you have at home, warn you about expiry dates and suggest dishes                 | Google Cloud Firestore                                                                    |
| Saved recipes, shopping templates, meal plans, shopping and spending history, and the products you add most often                                                                         | To provide these features                                                                     | Google Cloud Firestore                                                                    |
| Notification token, app language and your notification choices, if you turn on notifications about shared lists (Android)                                                                 | To send you those notifications                                                               | Google Cloud Firestore and Firebase Cloud Messaging                                       |
| Reports you send about an AI recipe: the recipe, the reason and your optional comment                                                                                                     | To review problems with AI recipes                                                            | Google Cloud Firestore                                                                    |
| App usage events (for example "list created", "item added", "paywall viewed"), your account ID, an app instance ID and device/OS information                                              | To understand how the app is used and improve it                                              | Google Analytics for Firebase                                                             |
| Crash and error reports, with your account ID and device/OS information                                                                                                                   | To find and fix problems                                                                      | Firebase Crashlytics                                                                      |
| Subscription status and purchase history                                                                                                                                                  | To unlock Premium features and process one-time support purchases                             | RevenueCat, Cloud Firestore, and Apple App Store / Google Play, which process the payment |
| Reminder times, app settings and the contents of the home-screen widget                                                                                                                   | To show your reminders, settings and widget                                                   | On your device                                                                            |

We do **not** sell your data, show ads, or use your data for advertising.
We never see your payment card details; Apple and Google process payments.

## AI dish ideas

Dish ideas are optional. Before the first request the app asks for your
permission, and nothing is sent to an AI provider if you decline.

When you ask for dish ideas, we send the names of products in your pantry,
which of them expire soon, the app language, and any options you choose
(cooking time, meal type, servings, "only from my pantry", and a wish you
type). The request goes through our server to **Cloudflare Workers AI**. If
Cloudflare is unavailable, over its limit, or returns an unusable answer, the
same data is sent to **Groq**. Some requests may therefore reach both.

We do not add your email, account ID, list titles or notification token to
these requests. Please do not type personal information into product names or
the wish field. Our server keeps the request and the generated ideas in
memory for up to ten minutes, so that repeating a request is faster. We do not
save the wish in our database or use it for anything else.

You can withdraw permission at any time in the AI settings on the pantry
screen. This stops future requests, not ones already processed.

## Product suggestions, barcodes and recipe search

- **While you type a new item.** After you type two or more characters, the
  text and the app language are sent to **Open Food Facts** to suggest product
  names. Please do not type personal information there.
- **Barcode scanning.** The app uses the camera only when you choose to scan.
  Images are processed on your device and are not saved or uploaded. The
  barcode number and the app language are sent to Open Food Facts to find the
  product name. The microphone is not used.
- **Recipe search.** The words you search for and the recipe pages you open are
  requested from **Wikibooks** (Wikimedia Foundation).

We do not send your email or account ID with these requests. Like any website,
these services receive your IP address.

## Who can see your lists and pantry

Only you and the people you share them with, up to 10 people per list or
pantry.

- Anyone on a list can see and edit its items and add other people by email.
- Anyone in a shared pantry can see and edit its products and invite others.
- Members of a shared pantry can see your name next to products you change. If
  your account has no name, they see the part of your email address before "@".
  People on a list can see your account name when you share that you are going
  shopping.
- **Invitation links** work for 7 days or until they are revoked. Anyone who has
  a working link can join, so send it only to people you trust. Someone who
  opens a link in the app sees the name of the list or pantry before joining.

An owner cannot currently remove another member in the app. Members can leave,
or the owner can delete the list or pantry. Contact us if you need help.

## Service providers

These services process data under their own privacy terms:

- Google Firebase (sign-in, database, server functions, notifications,
  analytics, crash reports, app verification, invitation page) — https://firebase.google.com/support/privacy
- RevenueCat (purchases) — https://www.revenuecat.com/privacy
- Cloudflare (AI dish ideas) — https://www.cloudflare.com/privacypolicy/
- Groq (backup for AI dish ideas) — https://groq.com/privacy-policy
- Open Food Facts (product suggestions and barcodes) — https://world.openfoodfacts.org/privacy
- Wikimedia Foundation (recipe search) — https://foundation.wikimedia.org/wiki/Policy:Privacy_policy
- Google Sign-In and Sign in with Apple, if you choose to sign in with them

Data may be processed in the United States and other countries where these
providers operate.

## Retention and deletion

We keep your data while your account exists. You can delete your account at
any time in the app: **Profile → Delete account**. This permanently deletes
your account, your personal data in our database, and every list and shared
pantry you own (for everyone they were shared with). It also removes you from
lists and pantries other people shared with you. Products you added to other
people's lists and pantries stay there, and a shared pantry may still show the
name saved with them. Contact us if you want that name removed. You can also
request deletion without the app — see our
[account deletion page](./delete-account.md).

Deleted data is removed from our live database shortly after you delete it, and
from provider backups within their standard backup cycles (typically up to 30
days). Analytics data is retained by Google Analytics for up to 14 months. It
is linked to your account ID, not to your email. Providers that have already
received a request keep it according to their own terms.

An active subscription is billed by Apple or Google; cancel it in your App
Store or Google Play account settings — deleting your ListNest account does
not cancel it automatically.

## Children

ListNest is not directed at children under 13, and we do not knowingly
collect data from them.

## Your rights

Depending on where you live (for example under the GDPR or US state privacy
laws), you may have the right to access, correct, export or delete your
data. Contact us at the address below and we will respond within 30 days.

## Changes

We will update this page when our practices change and revise the effective
date above.

## Contact

khmelovski+androidStore@gmail.com
