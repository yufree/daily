---
title: Stuffing a 231 MB workspace into one megabyte
date: '2026-12-26'
linkTitle: https://kevinushey.github.io/blog/posts/2026-12-26-stuffing-a-231-mb-workspace-into-one-megabyte.html
source: Notes on Programming
description: |2-
   <p>Over the past couple of weeks, I’ve been working on an R package called
  <a href="https://github.com/kevinushey/rws"><strong>rws</strong></a>. It’s built to serialize R
  workspaces as quickly and compactly as possible. As I write this, <strong>rws</strong>
  is still under development and isn’t yet on CRAN.</p>
  <p>This blog post will explore some of the compression codecs that make this
  possible, by way of a slightly silly challenge: taking a fairly ordinary R
  workspace, and seeing if we can stuff it into a single megabyte.</p>
  <section class="section level2" id="the-workspace">
  <h2 ...
disable_comments: true
---
 <p>Over the past couple of weeks, I’ve been working on an R package called
<a href="https://github.com/kevinushey/rws"><strong>rws</strong></a>. It’s built to serialize R
workspaces as quickly and compactly as possible. As I write this, <strong>rws</strong>
is still under development and isn’t yet on CRAN.</p>
<p>This blog post will explore some of the compression codecs that make this
possible, by way of a slightly silly challenge: taking a fairly ordinary R
workspace, and seeing if we can stuff it into a single megabyte.</p>
<section class="section level2" id="the-workspace">
<h2 ...