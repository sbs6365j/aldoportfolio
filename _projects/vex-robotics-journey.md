---
title: VEX Robotics Journey
summary: Team 8068Y Isomagnetic, four robots in one season of VEX Override.
order: 1
year: "2026-2027"
role: Lead builder and coach, 8068Y Isomagnetic
tags: [Robotics, VEX V5, Engineering notebook]
# image: /assets/img/vex.jpg
---

I'm on 8068Y Isomagnetic from the School of Science and Technology, Singapore. There are five of us. Aidan codes and coaches, Medhansh drives and builds, Kingsley, Cyril and I build. My job on paper is lead builder and coach. In practice I ended up doing most of the game research, the drivetrain and lift research, and a lot of the notebook.

This season's game is Override. You stack pins and cups on goals, flip toggles to your colour so the yellow pins count for you, and fight over the midfield at the end. We went through four robots, and the main thing I learned is that the robot we were proudest of was usually the one we rebuilt next.

[Our engineering notebook](https://docs.google.com/document/d/1WXrX1G-skczJvkLY1WpFwZgIRSPd-l5GunVIJUeaPKY/edit) has everything in detail. Every line in it was written by us.

## Before building anything

We spent April reading the game manual rule by rule and writing down what each rule meant for design and strategy. It was slow, but it stopped us from building things that would get us disqualified. I also wrote the point breakdown. A yellow pin is worth 10 and an alliance pin is worth 5, so toggles matter a lot more than they look like they do at first.

For the drivetrain I compared standard, H-drive, mecanum and holonomic. We went with six wheels (four omni, two traction), 2.75 inch, 360 rpm, on four 11W motors. Honestly, part of that was that our lab didn't have enough 5.5W motors. We wrote that down at the time.

## Robot 1 to 4

**Robot 1** had a double reverse four-bar lift (DR4B) and a pneumatic claw. We made it to the quarterfinals at Blanks, but the robot nearly tipped over several times when the lift went up, and after a few hits from other robots it could barely lift. One of our alliance partners had a DR6B tip over in qualifications and we lost that match, which made it pretty clear it wasn't only our problem.

**Robot 2** was my call to change the lift to a continuous one, mainly for stability and because it could take hits better. We also went up to a 450 rpm, 55W drive since Robot 1 got out-pushed. At IDE we didn't make it to eliminations, which was disappointing, and what we learned there fed straight into Robot 3.

**Robot 3** went back to bar lifts after we watched match footage from MOA and timed how fast other teams scored. We built a reverse six-bar linked to a four-bar, so the heavy part stays low. At Robo Rumble we went 4-2-0 in quals and were the ninth seeded alliance with 8068E. In eliminations it fell apart. The build quality was bad, and we said so in the notebook. We put "keep fixing it" and "rebuild" into a weighted decision matrix. Rebuild won, 398 to 386.

**Robot 4** has a four-bar lift, a ratchet claw (one motor opens the claw and spins the flex wheels), odometry pods, and active toggles on the sides that read the toggle colour with a sensor. At SingVEX we went 5-1-0 in qualifications and finished 8th of 54. We got knocked out in the quarterfinals with 81819C.

## What I worked on after SingVEX

Two things stood out from SingVEX. Our 44W drive got pushed around by 55W robots, and the plastic pulleys we used as wall gliders kept cracking when we got hit. I redid the wall gliders with a 24-tooth metal gear on a screw joint, so it spins freely along the wall and sits lower. It's on all four corners now. It also keeps us at the right distance from the wall for the sensor to read the toggle. Aidan added a piston brake after seeing 8076Z use one, which presses a flex wheel into the mat so we can hold our ground when defending.

We also looked back at the quarterfinal loss and realised we should have swapped roles with our partner, since our drive was better at defending. After that we wrote down every match strategy we could think of and built a small Python tool that uses OPR and TrueSkill to predict matches.

## What I'd do differently

I'd test earlier. We lost a lot of time to problems that a couple of hard hits in practice would have shown us.
