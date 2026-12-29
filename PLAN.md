# Private use

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Let companies use or train a shared world model without showing their video: embeddings only, sealed hardware, scrambled video or shared updates.

## Has anyone done it?
Nearly. Not sold for world models as far as I found, but the same job is already done nearby: NVIDIA's free FLARE toolkit trained its own self-driving models across countries without moving raw data, Sherpa.ai sells shared training to manufacturers, and sealed graphics-card computing works with any model.

## What is still missing
A named buyer who refused a cloud world model because of footage. A hosted world model shown running in sealed hardware or on protected embeddings, with tests that prediction and planning still work. Shared training of a world model between companies that do not trust each other, beyond papers. I found no JEPA model trained on video scrambled with a secret key. Protopia AI, a possible neighbour that scrambles model inputs, blocked access, so I could not check it.

## The simplest thing people would do instead
Run the model on site or on the robot. NVIDIA's Cosmos-Predict2.5 code is openly licensed, and Stanhope AI says its roughly 20-million-parameter world model runs on a drone with no cloud. Otherwise rent a sealed graphics-card machine and load any model, or blur the video and sign a contract.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
