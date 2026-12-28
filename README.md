# bira.pizza UI

**bira.pizza** is a mobile app that shows where your friends are going out tonight, on an isometric map of Istanbul. This repository is a showcase of its interface: screenshots and recordings of the running app. The source code is in a private repository.

![Five screens of the app: sign-up, map, venue, profile and streak](hero.png)

Designed in **Figma** by Batu Yılmazer. Built with **React Native 0.83**, **Expo 55** and **TypeScript**. Animations run on **Reanimated 4**, **Gesture Handler** and **React Native Skia**; the map is **MapLibre**.

## Animations

| Sign-up on a folding map | Sticker you can peel off | Streak fire |
| :---: | :---: | :---: |
| <img src="gifs/01-signup-map-fold.gif" width="250" alt="A paper map unfolds one panel per sign-up step"> | <img src="gifs/05-sticker-peel.gif" width="250" alt="A sticker curls, comes off and falls down"> | <img src="gifs/06-streak-fire.gif" width="250" alt="Flames burn behind the streak count"> |
| The paper map unfolds one panel with each step. Drawn with Skia. | "Going out tonight" is a sticker. It curls under the finger, comes off and falls, with its own physics. | The flames are drawn live, and get weaker as the streak runs out. |

| Friend profile over the map | Photo flies from list to profile | Venue profile |
| :---: | :---: | :---: |
| <img src="gifs/03-friend-profile.gif" width="250" alt="A profile closes around the map while it flies to the friend"> | <img src="gifs/04-photo-flight.gif" width="250" alt="A friend's photo flies from the list into the profile"> | <img src="gifs/07-venue-profile.gif" width="250" alt="A venue opens under a hanging sign and scrolls to a podium"> |
| The map flies to the friend while the poster closes around it. | The photo leaves its row, grows and lands in its frame, and goes back the same way. | A hanging sign, a shutter that comes down near closing time, and a podium of regulars. |

| Friends and venues | "Are you here?" | Location permission |
| :---: | :---: | :---: |
| <img src="gifs/02-map-pins.gif" width="250" alt="Pins fold away and stand up in a wave"> | <img src="gifs/08-venue-question.gif" width="250" alt="A sign, a crowd and buttons drop into place"> | <img src="gifs/09-location-poster.gif" width="250" alt="Pins pop up on a poster"> |
| Pins fold down and stand up in a wave that starts at the touch. | Sign, crowd and buttons build up on one clock. | A poster explains why the app asks before iOS does. |

## Screens

| Opening | Code | Username | Visibility |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/01-opening.png" width="190" alt="Opening"> | <img src="screenshots/02-code.png" width="190" alt="Email code"> | <img src="screenshots/03-username.png" width="190" alt="Username"> | <img src="screenshots/04-visibility.png" width="190" alt="Who can see you"> |

| Map | Venues | Friends on the map | Location |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/06-home.png" width="190" alt="Map at the Bosphorus"> | <img src="screenshots/07-venues.png" width="190" alt="Venues tab"> | <img src="screenshots/08-friends-map.png" width="190" alt="Friends tab"> | <img src="screenshots/05-location.png" width="190" alt="Location permission poster"> |

| Venue | Regulars | Venue question | Streak |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/12-venue.png" width="190" alt="Venue profile"> | <img src="screenshots/13-leaderboard.png" width="190" alt="Podium of regulars"> | <img src="screenshots/14-question.png" width="190" alt="Are you at this venue?"> | <img src="screenshots/10-streak.png" width="190" alt="Streak"> |

| Profile | Friends | Notifications | Settings |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/09-profile.png" width="190" alt="Own profile"> | <img src="screenshots/11-friends.png" width="190" alt="Friends and requests"> | <img src="screenshots/16-notifications.png" width="190" alt="Notifications"> | <img src="screenshots/15-settings.png" width="190" alt="Settings"> |

## About the recordings

Recorded in the iOS Simulator (iPhone 17 Pro) from a pre-release build. The people, visits and opening hours are demo data. Waiting time between taps is cut from the GIFs; the animations play at their real speed.

## Credits

Map artwork: [Isometric Istanbul](https://isometricistanbul.com), based on 3B İstanbul, © İstanbul Büyükşehir Belediyesi ([İBB Open Data Licence](https://data.ibb.gov.tr/tr/license)). Sea imagery © Google.

© Batu Yılmazer. All rights reserved. The map artwork belongs to its owners.
