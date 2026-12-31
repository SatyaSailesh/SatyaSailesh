<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./art/sailesh.png">
  <img width="100%" src="./art/sailesh.gif" alt="Kotla Satya Sai Sailesh — Full-stack developer">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/kotla-satya-sai-sailesh-09713a321/"><b>LinkedIn</b></a> &nbsp; / &nbsp;
  <a href="https://github.com/SatyaSailesh?tab=repositories"><b>Repositories</b></a> &nbsp; / &nbsp;
  <a href="https://leetcode.com/u/Satya_Sailesh/"><b>LeetCode</b></a>
</p>

I’m **Sailesh**, a computer science student at **Amrita Vishwa Vidyapeetham, Chennai** (Class of 2028).

I like problems I can draw on a map. So far, that’s taken me from planning delivery routes to estimating the temperature a kilometre below the ocean’s surface.

## Three problems I’ve worked on

<details open>
<summary><strong>InviteRoute</strong> &nbsp; · &nbsp; Is the nearest stop always the best next stop?</summary>

**InviteRoute** compares a greedy route with an exact solution. In this six-point example, the nearest-neighbour route travels **34.5 units**. Held–Karp finds a **24.4-unit** round trip. Watch where the orange route doubles back.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./art/route.png">
  <img width="100%" src="./art/route.gif" alt="Same six locations, two round trips. Nearest neighbour takes 34.5 units, while Held–Karp takes 24.4 units.">
</picture>

I used Dijkstra’s algorithm to find distances between stops, then implemented both ways of choosing the visit order. The React visualiser lets you compare the routes.

`Java` `React` `Graph algorithms`

</details>

<details>
<summary><strong>OceanEmbed</strong> &nbsp; · &nbsp; What can surface readings tell us about deep water?</summary>

I worked on the model and API for estimating subsurface temperatures in the northern Indian Ocean. The model takes surface observations and a target depth, then estimates the temperature and its uncertainty.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./art/ocean.png">
  <img width="100%" src="./art/ocean.gif" alt="Illustration of temperature changing with depth between the ocean surface and 1,000 metres. The curve is illustrative, not measured data.">
</picture>

[Explore the repository ↗](https://github.com/SatyaSailesh/OceanEmbed)

`Python` `PyTorch` `FastAPI`

</details>

<details>
<summary><strong>CivicConnect</strong> &nbsp; · &nbsp; Who should handle a pothole report?</summary>

Two people can report the same pothole from slightly different locations. I built a check for nearby reports and routing rules that use the complaint category, location and jurisdiction to choose a department.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./art/city.png">
  <img width="100%" src="./art/city.gif" alt="Illustrative map of two nearby reports and the steps for checking, assigning and following up on a complaint.">
</picture>

Residents can track progress. The system escalates overdue complaints automatically.

`React` `Node.js` `Express` `MongoDB`

</details>

## On my desk

**TimetableLM** · “I can’t teach on Wednesdays after 2 PM.”

I’m exploring how to turn a sentence like that into a scheduling rule, then move as few classes as possible without double-booking a lecturer, room or student group.

---

**Open to software engineering internships and freelance React work.** [Get in touch on LinkedIn ↗](https://www.linkedin.com/in/kotla-satya-sai-sailesh-09713a321/)
