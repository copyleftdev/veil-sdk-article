---
title: "Your browser agent needs the password. Your LLM doesn’t."
published: false
description: "How a Rust worker can fill a password from a vault, check the live form before release, and test exactly what the model saw."
tags: rust, ai, security, opensource
cover_image: https://raw.githubusercontent.com/copyleftdev/veil-sdk-article/main/cover.png
---

Suppose your browser agent is halfway through a supplier portal when its session expires. It lands on a sign-in page. The model can recognize a password field and choose it. What would it learn from seeing the password itself?

I maintain VEIL, a Rust SDK for this handoff. The model gets a filtered view of the page and chooses a field. An application worker holds the authority to fill it. That gets the password out of the prompt, but it leaves a question for the worker: **where is this form about to send the value?**

## The address bar tells you only half the story

Imagine the application has approved one password fill on `login.supplier.example`. The page is on that host, the field is labeled **Password**, and the model has chosen it. But the form now submits to a different origin. A test that only searched the prompt for the password could pass even if the worker filled that form.

In VEIL, the application binds a secret reference to a grant. The grant identifies the session subject, the field, the allowed page and submission origins, the HTTP method, and the approved page digest. It also has a lease that can expire or be spent. Registering the reference gives the worker a handle and leaves the secret in the provider.

When the model requests a fill, the browser adapter measures the live form. If the worker can’t verify the destination, the attempt stops before the provider is asked to read the password. [Walk through the grant checks](https://copyleftdev.github.io/veil-sdk/architecture/grant/)

## Why check the form twice?

A vault read takes time. Between requesting the password and receiving it, the page can navigate or JavaScript can change the form. The observation that justified starting the read is now old.

The worker measures the form again when the provider returns. If the second observation fails the grant check, the value stays out of the browser. A single-use grant is still available for a later authorized attempt. Once the vault releases the value, the grant is spent, even if the browser subsequently fails to type it.

That detail changes how you handle retries. A browser timeout by itself tells you very little. You need to know whether release already happened. And once an authorized page receives a password, its own scripts can read the field. Choosing which destination to trust remains an application decision. [See the release and retry sequence](https://copyleftdev.github.io/veil-sdk/release-model/)

## Test what the model saw and what the browser received

You can try the handoff with Rust 1.90 or later. The example uses a synthetic support-case reference, an in-memory portal, and a scripted model. It runs locally without a model API key or cloud account.

```sh
git clone https://github.com/copyleftdev/veil-sdk.git
cd veil-sdk/sdk
cargo run --locked -p veil --example 05_worker
```

The last three lines are:

```text
outcome                     : Ok(Done)
the model ever saw the secret: false
the value reached the field  : true
```

The first line tells you the scripted model finished. The second comes from searching every recorded model request for the synthetic reference. The third comes from inspecting the adapter’s actions for a fill at the expected field index with the exact value. A worker that withheld every value would pass the privacy check and fail the task.

From the same directory, you can also run the test for the timing window:

```sh
cargo test --locked -p veil-vault --test vault external_release_authorizes_on_both_sides_of_the_read
```

That test counts provider reads. An unverifiable destination at the start means zero reads. A destination that becomes unverifiable during the read causes a refusal, and a later valid attempt can still succeed. [Source and runnable examples](https://github.com/copyleftdev/veil-sdk)

If you’re building browser agents, I’d be interested in one detail from your integration: **do you know the authorized login origin when you configure a credential, or do you first discover it during a redirect?** That’s the point where an SDK’s grant model meets the way real sign-in flows work.
