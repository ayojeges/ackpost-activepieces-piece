# AckPost Activepieces Piece

Schedule, approve, publish, and prove social content across brands with AckPost.

## Setup

1. Create an API key at AckPost Settings > Developer > Create API key
2. Find your Workspace ID at AckPost Settings > Workspace
3. Configure the AckPost connection in Activepieces with these credentials

## Actions

| Action | Description |
|---|---|
| Create Draft | Create a new social media post draft |
| Publish Draft | Publish an existing draft immediately |
| Create Blog Post | Create an article in AckPost Article Studio |

## Triggers

| Trigger | Description |
|---|---|
| New Publish Proof | Triggers when a post is published and proof is captured |

## Submitting to Activepieces

1. Fork https://github.com/activepieces/pieces-framework
2. Copy `piece-ackpost` into `packages/pieces/`
3. Add `piece-ackpost` to `packages/pieces/src/index.ts`
4. Create a pull request
5. Activepieces reviews and merges, then lists it on `activepieces.com/integrations/ackpost`
