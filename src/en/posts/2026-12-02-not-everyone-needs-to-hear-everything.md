---
layout: post.njk
translationKey: alla-behover-inte-hora-allt
title: "Not everyone needs to hear everything"
subtitle: "We would never let every service in a system receive every message. Yet we often organize people exactly that way."
eyebrow: "Organization · systems thinking · an idea in progress"
dek: "Three hundred people, one hour, one shared introduction. Everything said is relevant to someone. The question is how much of it is relevant to each person, and what it costs to have everyone listen to everything. This is an attempt to think about communication in an organization the way we think about architecture."
description: "On all-hands meetings, coordination overhead and the difference between sharing information and sharing understanding – and what happens if you design communication in an organization like a distributed system."
date: 2026-12-02
image: "/assets/images/hora-allt-hero.en.svg"
imageAlt: "Two networks side by side. On the left, one sender reaches all forty-eight receivers with a line each. On the right, the sender goes through three topics, and only the receivers affected by a topic light up."
chips:
  - "Broadcast isn't transparency"
  - "Coordination overhead"
  - "Signal and noise"
  - "Pub/sub for people"
---
  <p class="lead">Picture a PI planning event. Three hundred people gather for a shared introduction, and for an hour strategies, initiatives, technical constraints and plans for the coming months pass by on the screen. Everything said is probably relevant to someone. But if we drew the same thing as a system, most of us would react immediately: one sender, three hundred receivers and every message to everyone. <strong>What would happen if we designed communication in an organization as deliberately as we design a system?</strong></p>

  <section class="section">
    <div class="copy">
      <p class="eyebrow">01 · The thought</p>
      <h2>Having heard is not having understood</h2>
      <p>There are good reasons to bring a whole organization together. Understanding why we do something, where we're heading and how our own work connects to everyone else's has a value no document can quite replace. This is not a post against all-hands meetings.</p>
      <p>But somewhere along the way we seem to have started confusing two things: shared understanding and shared exposure to information. They sound alike, but they're quite different. The first is about what people can do with what they know. The second is only about what has passed through their ears.</p>
      <p>Perhaps we've made the meeting the solution to more communication problems than it was actually built for.</p>
      <div class="quote">That 300 people have heard the same presentation mainly means one thing: that 300 people have heard the same presentation.</div>
    </div>
  </section>

  <section class="section">
    <p class="eyebrow">02 · The hidden cost</p>
    <h2>The meeting that cost seven weeks</h2>
    <p class="copy">When we book a meeting, we see its length in the calendar. What we don't see is its total cost. One hour for ten people is ten hours of work. One hour for three hundred people is three hundred.</p>
    <div class="metrics">
      <div class="metric"><strong>1 hour</strong><span>What shows up in the calendar.</span></div>
      <div class="metric"><strong>300 hours</strong><span>What it actually takes when 300 people attend.</span></div>
      <div class="metric"><strong>7.5 weeks</strong><span>One person's full-time work, counting 40-hour weeks.</span></div>
      <div class="metric"><strong>243 hours</strong><span>If 90 percent of the content has low relevance for 90 percent of the participants.</span></div>
    </div>
    <p class="copy" style="margin-top:28px">It doesn't have to be expensive. If the meeting prevents weeks of misdirected development, it's an excellent investment. But the last number is worth pausing on. It's a thought experiment, not a measurement, and the 90 percent is an assumption. Still, it points to something that's easy to miss.</p>
    <div class="rule">The cost of a presentation grows with the number of listeners. Its <em>value</em> doesn't necessarily.</div>
  </section>

  <section class="section">
    <p class="eyebrow">03 · The parallel</p>
    <h2>The all-hands is a broadcast message</h2>
    <p class="copy">For anyone who builds systems, there's something familiar here. Back in the 1970s Fred Brooks showed that the number of communication paths in a group grows as n(n−1)/2. With three hundred people that's 44,850 possible pairs. No organization can have everyone talk to everyone.</p>
    <p class="copy">In a way, the all-hands is a clever answer to that problem. One sender, many receivers, and the cost grows linearly instead of quadratically. But the cost doesn't disappear. It moves to the receivers, each of whom has to filter out what concerns them. And the call is synchronous: everyone blocks until the last slide has been shown.</p>
    <p class="copy">In a distributed system we would hardly settle for that. We would try to create clear areas of responsibility, relevant flows of information and deliberate dependencies. A system where everything needs to know about everything becomes hard to scale, hard to change and hard to understand.</p>
    <div class="table-wrap" style="margin-top:28px"><table>
      <thead><tr><th>In the system</th><th>In the organization</th><th>What it can look like</th></tr></thead>
      <tbody>
        <tr><td>Broadcast</td><td>Everyone gets all information at once</td><td>The all-hands</td></tr>
        <tr><td>Publish/subscribe</td><td>Those affected take in what affects them</td><td>Targeted coordination meetings</td></tr>
        <tr><td>Loose coupling</td><td>Teams can work without waiting for each other</td><td>Clear areas of responsibility</td></tr>
        <tr><td>Contracts and APIs</td><td>Teams share goals, constraints and expectations</td><td>A shared planning document</td></tr>
        <tr><td>Asynchronous messages</td><td>Everyone reads at their own pace</td><td>Written material before the meeting</td></tr>
        <tr><td>Observability</td><td>Information is there when it's needed</td><td>Searchable documentation</td></tr>
      </tbody>
    </table></div>
    <p class="copy" style="margin-top:28px">The analogy doesn't hold all the way, of course. People aren't services. We need context, relationships and sometimes information whose significance we don't know yet. But if Conway's law is right, and systems tend to mirror the communication structure of the organizations that build them, then that communication structure deserves the same care as the architecture.</p>
  </section>

  <section class="section">
    <p class="eyebrow">04 · What the research says</p>
    <h2>Coordination is work too</h2>
    <div class="copy">
      <p>Organizational research talks about <em>coordination overhead</em>: the resources spent on coordinating the work rather than doing it.</p>
      <p>In 2015 Geimer and colleagues published a study of meeting effectiveness that points out, among other things, that people are often invited to meetings with little personal relevance. A systematic literature review of methods for large-scale agile development, by Edison, Wang and Conboy, describes something similar. The time spent in large joint planning meetings, PI planning in SAFe included, is singled out as a form of waste – while the same meetings are described as valuable for transparency and collaboration.</p>
      <p>Roels and Corbett approach the question from another angle. They model teams that alternate between producing and coordinating, where coordination resolves problems but takes time away from production. What works in a small team doesn't necessarily work in a large one. Interestingly, they also show that a fixed meeting schedule works well for very large teams. That suggests large, recurring coordination events have their place. The question is rather what they should contain.</p>
      <p>The interesting part is the tension. Too little coordination leads to duplicated work, wrong decisions and local optimization. Too much coordination leaves the organization with less and less time for the very thing being coordinated.</p>
    </div>
    <div class="quote">There's probably an optimal level. It rarely lies where everyone is invited to everything.</div>
  </section>

  <section class="section">
    <p class="eyebrow">05 · Attention</p>
    <h2>Good information at the wrong receiver is noise</h2>
    <div class="copy">
      <p>There's another problem with having everyone hear everything, and it may be the most important one. Signal processing talks about the signal-to-noise ratio. A signal doesn't have to be weak to be hard to pick up. It's enough for it to be surrounded by enough noise.</p>
      <p>In a planning meeting the noise is rarely bad information. It's often excellent information that has ended up with the wrong receiver. But for the person receiving it, the effect is the same.</p>
      <p><em>Team Topologies</em> by Matthew Skelton and Manuel Pais makes cognitive load a design parameter: a team shouldn't have to carry more than it can handle. The same idea applies here. Attention is a limited resource, and every item on the agenda draws from the same account.</p>
      <p>Someone who has spent forty minutes listening to issues that don't touch their own work is no longer particularly sharp when something suddenly does. So we're not just spending time. We also risk weakening the impact of exactly what we most wanted to get across.</p>
    </div>
    <div class="rule">More information can lead to <em>less</em> understanding.</div>
  </section>

  <section class="section callout big">
    <p class="eyebrow">06 · A suggested order</p>
    <h2>Four questions before every agenda item</h2>
    <p class="copy">This isn't a new framework. It's mostly a way of making the choice of communication channel deliberate, instead of everything ending up in the all-hands because that's where everyone already is.</p>
    <div class="flow">
      <div class="step"><b>1. Does everyone need to understand it?</b><span>Shared goals, priorities and changes that affect the whole organization. Then it belongs in the all-hands.</span><span class="arrow">→</span></div>
      <div class="step"><b>2. Does everyone need to be able to find it?</b><span>If it needs to be transparent but doesn't have to be taken in at the same time, a shared and searchable document is enough.</span><span class="arrow">→</span></div>
      <div class="step"><b>3. Do some people need to coordinate?</b><span>A concrete dependency between a few teams is best resolved by exactly those teams, together.</span><span class="arrow">→</span></div>
      <div class="step"><b>4. Is there value in doing it at the same time?</b><span>Decisions, dialogue, questions and relationships can justify being there together. Pure information transfer rarely does.</span></div>
    </div>
  </section>

  <section class="section">
    <p class="eyebrow">07 · A possible experiment</p>
    <h2>An hour can become forty minutes</h2>
    <p class="copy">If the purpose of the introduction is to give the organization the best possible conditions for the next increment, something in this direction would be worth trying. It doesn't replace PI planning. It distills its shared opening.</p>
    <div class="table-wrap" style="margin-top:28px"><table>
      <thead><tr><th>Time</th><th>Content</th><th>Question answered</th></tr></thead>
      <tbody>
        <tr><td>5 min</td><td>Purpose and context</td><td>Why are we here?</td></tr>
        <tr><td>10 min</td><td>Current state and lessons learned</td><td>What has changed since last time?</td></tr>
        <tr><td>10 min</td><td>Goals and priorities</td><td>What matters most now?</td></tr>
        <tr><td>5 min</td><td>Shared constraints</td><td>Which conditions apply to everyone?</td></tr>
        <tr><td>5 min</td><td>Risks and dependencies that affect everyone</td><td>What do we need to solve together?</td></tr>
        <tr><td>5 min</td><td>Questions and next steps</td><td>How do we carry this into planning?</td></tr>
      </tbody>
    </table></div>
    <p class="copy" style="margin-top:28px">The rest of the content doesn't disappear. It moves to where its receivers are.</p>
    <div class="cards">
      <div class="card"><span class="tag keep">The all-hands</span><h3>Direction and priorities</h3><p>Why we do what we do and what matters most now. This is what everyone actually needs to carry with them.</p></div>
      <div class="card"><span class="tag keep">The all-hands</span><h3>Risks that affect everyone</h3><p>Dependencies and risks no single group can solve on its own. Here there's value in everyone hearing the same thing at the same time.</p></div>
      <div class="card"><span class="tag assess">Targeted forum</span><h3>Dependencies between a few teams</h3><p>An API that's changing, a delivery that has to come before another. Let those affected talk, and write down what they agreed on.</p></div>
      <div class="card"><span class="tag assess">Targeted forum</span><h3>Technical deep dives</h3><p>Invaluable to those who will build it. For everyone else they're mostly noise, however good they are.</p></div>
      <div class="card"><span class="tag remove">Written material</span><h3>Feature walkthroughs</h3><p>Good to be able to find, rarely necessary to listen to together. Publish them before the meeting.</p></div>
      <div class="card"><span class="tag remove">Written material</span><h3>Local status</h3><p>What changes every week belongs where it can be updated every week, not on a slide shown once.</p></div>
    </div>
    <p class="copy" style="margin-top:28px">And if the shared content only fills thirty-five minutes, nobody needs to pad out the rest.</p>
    <div class="rule">Twenty minutes shorter for 300 people is <em>100 hours</em>. Two and a half work weeks, every time.</div>
  </section>

  <section class="section">
    <p class="eyebrow">08 · How do we know if it got better?</p>
    <h2>Measure understanding, not attendance</h2>
    <p class="copy">It's easy to measure how many attended, how long the meeting lasted and whether everyone got to show their slides. It's much harder to measure what the meeting actually achieved. An experiment needs different measures.</p>
    <div class="table-wrap" style="margin-top:28px"><table>
      <thead><tr><th>We usually measure…</th><th>We could measure…</th></tr></thead>
      <tbody>
        <tr><td>How many attended</td><td>How much of the introduction felt relevant</td></tr>
        <tr><td>That the agenda was kept</td><td>Whether participants can recall the organization's top priorities</td></tr>
        <tr><td>That everyone got to present</td><td>Whether teams know which other teams they need to coordinate with</td></tr>
        <tr><td>Number of presentations</td><td>How many dependencies were discovered only after planning</td></tr>
        <tr><td>Length of the meeting</td><td>Total participant time</td></tr>
      </tbody>
    </table></div>
    <p class="copy" style="margin-top:28px">If participant time goes down without understanding or planning getting worse, we've probably gained something. If we instead get more misunderstandings, discover dependencies too late or lose sight of the whole, we've gone too far. Both outcomes would be worth knowing. That's what separates an experiment from an opinion.</p>
  </section>

  <section class="section">
    <p class="eyebrow">09 · So far</p>
    <h2>Transparency doesn't have to mean attendance</h2>
    <p class="copy">The goal isn't an organization with as few meetings as possible. An organization that never coordinates is unlikely to be effective. What we can do, though, is distinguish more clearly between three things that today often end up in the same room.</p>
    <div class="cards">
      <div class="card"><h3>Shared direction</h3><p>What everyone needs to understand. Belongs in the shared meeting.</p></div>
      <div class="card"><h3>Targeted coordination</h3><p>What those affected need to solve together. Belongs with the people it concerns.</p></div>
      <div class="card"><h3>Available information</h3><p>What everyone should be able to find when the need arises. Belongs in writing.</p></div>
    </div>
    <p class="copy" style="margin-top:28px">We need all three. But they don't have to be handled in the same meeting. Perhaps it's the same kind of minimalism we strive for in software development, only in organizational form. Not less functionality, but fewer unnecessary dependencies. Not less information, but less unnecessary information processing.</p>
    <div class="quote">The question isn't how to get everyone to listen. It's how to build an organization where everyone knows enough to do good work – without everyone having to know everything.</div>
    <div class="note"><strong>This is an idea in progress, not a finished proposal.</strong> It may well hold up worse in reality than on paper. Perhaps it's precisely the seemingly irrelevant presentation that one day connects two teams that would otherwise never have found each other. Have you tried something similar, or seen it go the other way? Feel free to share.</div>
  </section>

  <section class="section">
    <p class="eyebrow">Further reading</p>
    <ul class="copy">
      <li>Geimer, Leach, DeSimone, Rogelberg and Warr (2015). <a href="https://doi.org/10.1016/j.jbusres.2015.02.015">“Meetings at work: Perceived effectiveness and recommended improvements”</a>. <em>Journal of Business Research</em>.</li>
      <li>Edison, Wang and Conboy (2022). <a href="https://doi.org/10.1109/TSE.2021.3069039">“Comparing Methods for Large-Scale Agile Software Development: A Systematic Literature Review”</a>. <em>IEEE Transactions on Software Engineering</em>.</li>
      <li>Roels and Corbett (2024). <a href="https://doi.org/10.1287/mnsc.2021.03227">“Too Many Meetings? Scheduling Rules for Team Coordination”</a>. <em>Management Science</em>.</li>
      <li>Rogelberg, Kreamer and Gray (2026). <a href="https://doi.org/10.1146/annurev-orgpsych-031925-091223">“Thirty Years of Meeting Science: Lessons Learned and the Road Ahead”</a>. <em>Annual Review of Organizational Psychology and Organizational Behavior</em>.</li>
      <li>Fred Brooks (1975). <em>The Mythical Man-Month</em>.</li>
      <li>Matthew Skelton and Manuel Pais (2019). <em>Team Topologies</em>.</li>
      <li>Scaled Agile Framework. <a href="https://framework.scaledagile.com/pi-planning">“PI Planning”</a>.</li>
    </ul>
  </section>
