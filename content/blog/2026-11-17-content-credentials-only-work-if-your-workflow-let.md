---
title: "Content Credentials only work if your workflow lets them through"
description: "AI-assisted images can lose their Content Credentials between export and publication. Where the provenance chain breaks, and how to test your own."
date: "2026-11-17"
tags: ["data visualisation","design","industry","web"]
author: "tlbr.io team"
image: "https://images.unsplash.com/photo-1602524206684-fdf6393c7d89?w=1200&auto=format&q=80"
---

**The record of how an AI-assisted image was made is only as durable as the least careful step between creation and publication.**

That claim needs qualifying. Not every workflow loses the record, and the standard behind it was designed with loss in mind. But it is easy for nobody to be responsible for the journey as a whole. A designer generates or edits an image in a tool that records how it was made. Someone else crops it for a campaign. A third person uploads it to a website or social platform. Each step can be reasonable on its own and still leave the published file with no record of where it came from.

For brand and communications teams publishing AI-assisted imagery, that gap may matter more than which generator they chose. Choosing a tool that writes provenance data is the easy part. Making sure it reaches the audience is a separate job, and it needs an owner.

## What a Content Credential actually records

Content Credentials are the public-facing name for an open technical standard published by the [Coalition for Content Provenance and Authenticity (C2PA)](https://c2pa.org). It lets a tool attach a signed record, called a manifest, to an image, video or audio file. That record can state which software created or edited the file, what kinds of changes were made and whether generative AI was involved. Because the record is cryptographically signed, tampering with it can be detected.

The [Content Authenticity Initiative](https://contentauthenticity.org), founded by Adobe, promotes adoption across cameras, editing software and image generators.

The important detail is where the record lives. Usually it travels inside the file as embedded data, which is convenient but fragile. A step that re-saves the image without carrying the manifest across can remove it. The C2PA specification anticipates this. It describes "soft bindings", such as invisible watermarks or content fingerprints, that can help reconnect a stripped file with its record. Whether that recovery works depends on the tools involved and on someone looking it up.

A credential is better understood as a chain than a stamp.

## Where the chain is most likely to break

The likeliest weak points are the ordinary steps every image passes through, long after the AI tool has done its job. These are the places to test:

- **Export settings.** Presets designed to shrink files often discard metadata.
- **A second editing tool.** An application that doesn't support the standard may open the image, let you retouch it and save a new file with no history.
- **Your content management system.** Many systems generate resized or recompressed versions automatically, so the file visitors see may not be the one you uploaded.
- **Social and messaging platforms.** Uploads are often re-encoded. Whether credentials survive or are displayed varies by platform and can change without notice.
- **Screenshots.** A screenshot is a new image and carries none of the original record.

None of these is a failure on its own terms; each tool is making files smaller, faster or easier to share. The problem is cumulative, and it is invisible unless someone checks the file at the end of the journey rather than the start.

## Who is responsible for the journey?

It is natural to treat provenance as the job of whoever made the image. That makes sense for the decision to use generative AI, and for recording it. It makes less sense for keeping the record intact, because the designer rarely controls web export presets, the content management system or how social platforms process uploads.

This is where effort moves. The original act of recording often takes a click or happens automatically. Preserving it requires someone who can see across creative, web and social, and who has the authority to change a setting or a handover habit when it removes the record.

> Choosing a tool that writes provenance data is the easy part. Making sure it reaches the audience is a separate job.

When the chain does break, and sometimes it will, someone has to decide what happens next. Does the image carry a visible caption or note about AI involvement? Is the original, credentialed file archived so it can be produced if a client, journalist or regulator asks? These are policy decisions, and they belong in a brand or communications guideline rather than in a designer's memory.

## A small test worth running this month

Pick one AI-assisted image your team published recently. Download it from the live page or post, not from your shared drive, and upload it to the free [Content Credentials Verify](https://contentcredentials.org/verify) tool. Then do the same with the original file your designer exported.

If the original shows a record and the published version does not, trace the file backwards through each step until you find where it disappeared. A single export preset or automated resizing step can affect every image that passes through it, so one fix may cover many files.

Be cautious about what a result means. A missing credential shows the record did not survive; it does not prove anything about how the image was made. A surviving one tells viewers what the signing tool recorded, not whether the image is accurate or appropriate.

So treat provenance as a property of the published file, check it where your audience will see it, and give one person responsibility for the route between the two. A record that never reaches the audience cannot do the job it was created for.
