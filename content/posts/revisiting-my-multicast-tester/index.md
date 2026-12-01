---
title: "Revisiting My Multicast Tester: What Counts as a Pass?"
date: 2026-12-01
author: "Gary Wong"
slug: "revisiting-my-multicast-tester"
tags: ["networking", "multicast", "Rust", "AI", "architecture", "automation"]
categories: ["Tech"]
summary: "I put my original Java multicast tester next to its Rust successor to see how the tool, and the way I develop software, have changed."
description: "A screenshot-led comparison of a Java Swing multicast tester and mcast-rs, with a network architect's retrospective on twenty years of software development."
draft: false
---

It’s been a couple of months since my last post. I’ve been busy as the sole network architect at a neocloud provider in the region, moving between design reviews, build planning and the questions that come up when a design has to be built and operated.

I’ve also spent more time building software than I expected. To take stock of how I work now, I went back to the multicast tester I first wrote in Java about twenty years ago. It began with a requirement from a financial customer. I recently rebuilt it in Rust as a personal project called `mcast-rs`.

I opened both versions and asked myself what evidence I’d have at the end of a run. The difference between the two screens says quite a bit about how my approach has changed.

## Why I built a multicast tester

The customer needed to test whether a network could deliver **one million multicast packets to 1,000 receivers without a single packet missing at any receiver**. For each packet, the gap between its earliest and latest arrival across the receivers had to be **10 milliseconds or less**. A single missing packet or a single packet arriving outside that window would fail the test.

That requirement is why I wanted loss to be obvious on the screen. I built the Java tool to generate a numbered multicast stream and make gaps visible at the receiver as traffic arrived. Measuring the arrival spread across hosts requires receive timestamps, comparable clocks and a bound on measurement uncertainty. That part of the original requirement still motivates the Rust rewrite.

## The Java version put the receiver in front of me

The [original Java tool](https://github.com/svenuscf/mcast) had two Swing windows. On the sender I set the multicast group, UDP port, payload size, packet rate, TTL and interface. On the receiver I chose the group, port and interface, then watched the received count, loss count and packet rate.

[![Original Java Swing sender running on lo0 at 10 packets per second, with Stop enabled](java-sender.png)](java-sender.png)

*The original Java sender running on my Mac, sending 10 packets per second over loopback.*

[![Original Java Swing receiver in green with 21 packets received, zero loss and a rate of 10 packets per second](java-receiver.png)](java-receiver.png)

*The receiver during the same run. It had received 21 packets with zero loss, and all three counters were green.*

I then made the sender skip three sequence numbers while continuing to send. The receiver counted the gap and turned the loss field red. The receive count and rate stayed green because traffic was still arriving.

[![Original Java receiver showing 41 received in green, three missing packets in red and 10 packets per second in green](java-receiver-red.png)](java-receiver-red.png)

*The receiver after the deliberate sequence gap. The original receiver code detected all three missing sequence numbers in the live stream.*

That colour feedback is the part I wanted to keep. I could tell at a glance that traffic was flowing and that something had gone missing along the way.

## Green and red in the Rust rewrite

I repeated the visual check in Rust. In local mode, the tool sends and receives on the same host. The reception panel went green as the packets arrived in order. The screen shows both the running count and the measured packet rate.

[![Green mcast-rs Live panel while sending and receiving, with 19 packets received at 91 packets per second and zero gaps](rust-live-green.png)](rust-live-green.png)

*The Rust tool sending and receiving over loopback. At the moment of capture, 19 packets had arrived and no gaps had been observed.*

For the red capture, I ran the Rust receiver separately and fed it a controlled multicast stream over loopback. The test sender deliberately skipped sequence numbers 201 to 203. The panel turned red while the receiver was still taking packets, and it recorded 201 as the first missing sequence. The warning stays visible for the rest of the run.

[![Red mcast-rs receiver panel while traffic continues, showing three gaps and first missing sequence 201](rust-receiver-red.png)](rust-receiver-red.png)

*The Rust receiver at 214 packets received, with three gaps and traffic still arriving at 71 packets per second. The saved result recorded 397 of 400 expected packets and the exact missing range, 201–203.*

The clean run finished with all 400 packets received. Its reception panel shows zero missing packets, and the timing status is visible at the bottom of the same screen.

[![mcast-rs Live view after a loopback run, showing 400 of 400 received, zero missing, and timing unqualified](rust-live.png)](rust-live.png)

*The Rust Live view after a single-host multicast test. The run panel shows COMPLETE and zero current packets per second. The 100 PPS above the panel is the configured target, and the footer still displays the earlier “Running” message.*

[![mcast-rs Details view showing the run ID, loopback scope, 400 unique packets, and zero duplicates and reorders](rust-details.png)](rust-details.png)

*The same run in Details. The run ID ties the operator view to the saved records. Those records show complete delivery and an inconclusive overall result while timing is unqualified.*

## What changed underneath the interface

The old receiver used the first positive sequence number it saw as its starting point. If packet 98 was followed by 100, it could flag the missing 99. If a 100-packet run ended with packet 98, there was no later packet to reveal that 99 and 100 were missing. The Rust tool knows the expected sequence range, so it can account for missing packets at both ends of a finite run. It also tracks duplicates and reordering separately.

I can also close the terminal and let the measurement worker finish, then reattach to review the run. Resetting creates a new run ID and preserves the older result. If I change a setting and try again, I can go back to the first result and see what changed.

The separate multi-stream console extends that idea to coordinated tests. Each stream keeps its own sender, expected receivers, sequence numbers and saved results. The controller waits for the required receivers to report ready before starting the sender, and the expected receiver list stays fixed for the duration of the run.

Both Rust experiments ran on one host over loopback. They demonstrate clean delivery and controlled gap detection for a single stream. The 1,000-receiver timing target still needs qualified arrival timestamps, a measured clock uncertainty and a run at the intended scale.

## How my development workflow changed

**About twenty years ago, I tended to start with the program I needed that day.** For this sort of tool, I could build a small interface, open a socket and start learning from the packets. If I wanted to understand the receiver, I read the code around the receive loop and watched the counters move. The original source still has commented-out print statements next to the packet handling. When something behaved strangely, the quickest way forward was often to add one more print and run it again.

**About ten years ago, my attention was moving towards repeatability.** In network automation, the question became whether the next person could run the same change with the same inputs and get results they could compare. Version-controlled scripts, templates and automated checks made it easier to carry a working approach from one device or environment to another. I began thinking more about how to capture what a tool expected from its environment, because those assumptions were often what made a script work on my machine and fail elsewhere.

**Today I can explore more of the design before I settle on an implementation.** In the Rust project, the requirements, packet protocol, console behaviour and verification workflow each have an explicit place. A local socket test can run on macOS and Linux, while a Linux Docker job exercises coordinated endpoints and more involved cases such as a missing receiver, lost tail packets or a console reconnect. The same edge case can be checked again after the next change, with a saved result if the run fails.

AI changes the cost of doing that work. I can bring an agent into a design conversation while I’m still deciding what the tool should do, then ask it to turn a troublesome case into a test I can inspect. That gives me more chances to notice where I’ve skipped a decision. For example, if the brief says “wait until the receivers are ready”, I still need to say what ready means, how long to wait and what should happen if a receiver never responds. The implementation can move quickly once those questions have answers.

## What I’m taking into the bigger builds

The same habit has helped in the larger projects that have kept me busy. For point-to-point build planning, I want a link schedule I can regenerate and check for mismatched endpoints or missing dependencies. In agent-assisted troubleshooting, I want observations that could rule out the current theory. When building across platforms, I write down which behaviours must hold on each one. And for architecture governance, I want the next reviewer to be able to see what a decision depended on and when it should be revisited.

I still enjoy getting the first packet through. I also know the question that’s coming afterwards: if we run this again tomorrow, what will let us compare the two results? I try to answer that while the tool is still easy to change.

My next step with `mcast-rs` is to qualify the timing measurement on a small set of Linux receivers. Once I understand the uncertainty there, I can start asking what it would take to scale the test.
