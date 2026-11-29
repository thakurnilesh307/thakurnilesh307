# Nilesh Thakur

I'm a CS student at Northeastern. I've been doing robotics since my high school FRC team, and since then I've written the aero flap code for Northeastern Electric Racing's car and worked on a Stretch robot that solves a Rubik's cube. I'm also really into planes. I got started flying the A320 in FlightGear, I go plane spotting at Logan a lot, and I want to get my pilot's license someday. Flive is my way of putting both of those into one project.

## Flive

[Flive](https://flivemap.vercel.app) ([repo](https://github.com/thakurnilesh307/Flive)) is a live air traffic map for Boston Logan, JFK, and Heathrow. Zooming out shows flights worldwide. For planes heading into one of the three airports, it also predicts when they'll land/depart and which runway they'll use.

<img width="1831" height="968" alt="image" src="https://github.com/user-attachments/assets/6d5c1e5f-9ece-4491-88ef-3a0d96b96424" />


- Switch between BOS, JFK, and LHR, or search by callsign, airline, or airport
- Counts of aircraft in view, inbound, and on approach
- Arrivals, departures, and in-view tabs, sorted by distance from the map center
- Each flight shows airline, aircraft type, altitude, speed, position, and status, including the runway a plane is taxiing to
- A Results page with charts on how accurate the predictions have been
- Light and dark themes

### How it works

The backend is a FastAPI server running in Docker on an Oracle VM, behind Caddy for HTTPS. It polls adsb.fi every 5 seconds for Logan and every 10 seconds for JFK and Heathrow, and pulls the whole world from OpenSky every 90 seconds. METARs from aviationweather.gov are used to correct low altitudes for air pressure. Each browser gets the planes in its view over a WebSocket.

The frontend is React and TypeScript on Vercel, with MapLibre drawing the map so planes glide between updates instead of jumping.

The landing time and runway models are trained offline. A script pulls daily history from the adsb.lol archive, finds every landing and takeoff and the runway used, and checks those against OpenSky's arrival records (it catches 95 to 97% of landings, and 99 to 100% of what it finds is right). That becomes the training set, and the trained models get shipped to the VM.

<details>
<summary>Architecture diagram</summary>

<img width="1316" height="907" alt="Flive architecture diagram" src="https://github.com/user-attachments/assets/964623e1-a246-476a-94d7-a29be53c7620" />

</details>

## Other projects

**[Stretch Rubik's cube solver](https://github.com/joeechenn/rubiks-stretch)**<br>
A Hello Robot Stretch solves a Rubik's cube with help from a motorized platform that holds and spins the bottom center. Covers cube state detection, gripping, motion planning, and control, with MuJoCo used for simulation. In progress to solve in under 10 minutes.

<p>
  <img width="300" alt="Stretch gripper over the cube" src="https://github.com/user-attachments/assets/da6623cc-e2e0-49ea-b6f8-96575344394a" />
  <img width="300" alt="Cube tracking running next to the setup" src="https://github.com/user-attachments/assets/9bb4e607-5aaf-42f4-80d2-5f03204946b7" />
</p>


https://github.com/user-attachments/assets/1fda94df-a6ea-47dd-8fc7-b6677b58c006



**ATC runway scheduling simulator**<br>
Schedules arrivals and departures on a Pygame radar display and compares the schedule against ADS-B traffic from OpenSky.

**[LiDAR-dev](https://github.com/thakurnilesh307/LiDAR-dev)**<br>
LiDAR simulation using raytracing.

**[neetcode-submissions](https://github.com/thakurnilesh307/neetcode-submissions)**<br>
NeetCode solutions in Java.

---

<img src="https://skillicons.dev/icons?i=python,java,cpp,ts,react,aws,docker,git" alt="Python, Java, C++, TypeScript, React, AWS, Docker, Git" />

[nilesh-thakur.vercel.app](https://nilesh-thakur.vercel.app/)
