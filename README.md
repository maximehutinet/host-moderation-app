# HOST - Moderation & Debriefing tool for a mixed reality simulation

![HOST app screenshot](/app-screenshot.png)

This is an implementation of the moderation app component of [Maxime Hutinet's Bachelor Thesis](https://github.com/maximehutinet/host-server/blob/main/HOST_Bachelor_Hutinet_2020.pdf) in collaboration with the Geneva University Hospitals.

![HUG Logo](/hug-logo.png)

This component allows users to :

* Create new simulations
* Add participants and pair HoloLens glasses
* Trigger virtual events
* Send messages to one/all participants
* View livestream of the participant augmented view along with the main scene
* Create notes for debriefing
* Generate video and PDF debriefs
* Visualize previous simulations (comments, videos)

## Technologies

- Built using [Unity](https://unity.com/) with C#
- [Photon PUN2](https://www.photonengine.com/pun) for networking purposes and triggering virtual events

## The project

The project is composed of:

- A moderation app (this component) built using Unity
- [A media server](https://github.com/maximehutinet/host-server) built using Flask