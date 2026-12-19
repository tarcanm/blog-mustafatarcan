---
title: "Two Projects, One Planner"
date: 2026-12-18T18:21:51
modified: 2026-12-18T18:21:51
slug: two-projects-one-planner
status: publish
type: post
categories: [Supply Chain]
tags: [digital transformation, Production Planning]
excerpt: "The easiest way to find a staffing problem in a transformation budget is to sort the meeting invitations by name. Take a bottling plant, for example. At ten on Thursday morning, the SAP S/4HANA migration&#8230;"
---

<p>The easiest way to find a staffing problem in a transformation budget is to sort the meeting invitations by name.</p>
<p>Take a bottling plant, for example. At ten on Thursday morning, the SAP S/4HANA migration team needs the production planner to sign off on the purchasing data. At the same hour, the team implementing a new supply chain planning system wants her to review its first production schedule.</p>
<p>She declines both invitations. A supplier has just moved a delivery of bottle caps to Friday afternoon. The shift supervisor needs to know whether to keep the first run on Monday morning.</p>
<p>Neither team has put that order in its test plan.</p>
<figure><img loading="lazy" decoding="async" width="1200" height="800" class="wp-image-1693" src="https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-0.jpg" alt="Warehouse worker with a tablet between racks. Two projects, one planner." style="width:100%" srcset="https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-0.jpg 1200w, https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-0-300x200.jpg 300w, https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-0-1024x683.jpg 1024w, https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-0-768x512.jpg 768w" sizes="auto, (max-width: 1200px) 100vw, 1200px" /></figure>
<h2>What Friday means at the plant</h2>
<p>The caps will arrive before the warehouse closes. The people who check incoming packaging will have gone home. They start again on Monday, after the filling line is due to start. The planner switches the sequence so the crew can run a different bottle size using caps already on hand.</p>
<p>Now follow that same delivery through the two project rooms. The migration team checks the open purchase order against the supplier confirmation. Friday is correct. The planning team sees a receipt on Friday and enough caps to cover Monday’s production. Its proposed schedule uses the line beautifully.</p>
<p>Both teams could pass their tests. The planner would still have to catch every late Friday delivery herself.</p>
<p>SAP’s order and delivery scheduling distinguishes the delivery date from the date goods become available. Goods receipt processing time can cover checks and putaway, and the recipient’s working calendar matters. In this example, the planning interface has carried across the delivery date where the receiving system expects the date production can use the caps.</p>
<p>It takes very little time to compare two dates on a screen. It takes someone who knows when the inspection crew goes home to spot why they should differ.</p>
<h2>Who covers Thursday morning?</h2>
<p>Suppose each project asks for one day of the planner’s time a week. Her manager agrees to both requests and arranges cover for two days. On paper, even the staffing looks right.</p>
<p>The catch is that the migration team finishes loading the test data on Wednesday night. The planning team has until Friday to run its trial before IT refreshes the environment. Tuesday’s cover is of little use to either project. Thursday’s cover is a colleague who can publish the regular schedule but has never had to rearrange a packaging run.</p>
<figure><img loading="lazy" decoding="async" width="1200" height="675" class="wp-image-1694" src="https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-1.jpg" alt="Illustration of cartons at a receiving dock. Delivered or available?" style="width:100%" srcset="https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-1.jpg 1200w, https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-1-300x169.jpg 300w, https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-1-1024x576.jpg 1024w, https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-1-768x432.jpg 768w" sizes="auto, (max-width: 1200px) 100vw, 1200px" /></figure>
<p>Moving one meeting to the afternoon would help. A better use of Thursday would be to cancel both and ask the planner to walk the two teams through the same order while the data is still there.</p>
<p><strong>Give both projects one production decision to prove together.</strong></p>
<p>That changes what the sponsors have to pay for. Someone needs to run the plant schedule while the planner tests the exception. IT needs to keep that version of the data available long enough to correct the mapping and run the order again. If the next site uses a different inspection calendar, the team will need time to repeat the test there.</p>
<p>Put those hours against named people in the week the work falls due. When the same person appears twice, the sponsors can decide which milestone moves. Leaving both dates in place amounts to asking the planner to make that choice when she opens her inbox.</p>
<h2>What breaks at the second plant?</h2>
<p>There’s a good reason to do some of this work in parallel. While one plant moves to S/4HANA, another may still send orders from the old ERP system to the same planning application. The second plant gives the team a useful check on the fix.</p>
<p>Suppose the old interface already sends the date the caps are ready for use. A developer who adds inspection time to every incoming receipt could fix the first plant and make the second one wait twice. The symptom there would be a shortage warning for caps the warehouse could issue immediately.</p>
<figure><img loading="lazy" decoding="async" width="1200" height="675" class="wp-image-1695" src="https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-2.jpg" alt="Illustration of amber bottles on a filling line. Replay the production run." style="width:100%" srcset="https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-2.jpg 1200w, https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-2-300x169.jpg 300w, https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-2-1024x576.jpg 1024w, https://blog.mustafatarcan.online/wp-content/uploads/2026/12/two-projects-one-planner-2-768x432.jpg 768w" sizes="auto, (max-width: 1200px) 100vw, 1200px" /></figure>
<p>Keep a copy of each plant’s order and the schedule its supervisor would accept. Run both through the revised interface. Then move the delivery forward to Friday morning, early enough for inspection, and run them again. If the system still moves Monday’s first batch, the team may have taught it to avoid Fridays.</p>
<p>That last run is the one I’d want to see before signing off. It’s easy to protect a factory from missing caps by making every order arrive earlier. The business pays for that caution in extra stock, and a report on line stoppages alone will never show it.</p>
<p>For the next joint rehearsal, ask the planner to bring the last order she changed by hand. Give her Thursday morning back, arrange for someone else to cover the line and keep the test data until she can show the supervisor both schedules: the one she had to change and the one she’d happily leave alone.</p>

