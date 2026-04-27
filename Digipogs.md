# What are Digipogs?

> "Digipogs are digital [pogs](https://en.wikipedia.org/wiki/Milk_caps_(game)). Pogs are coin-shaped toys whose history and explanation are beyond the scope of this documentation. For the purposes of Formbar, digipogs are a currency that can be earned by interacting with the Formbar, and can be transferred to other users, presumably in exchange for some other good or service." - Formbar Wiki

***

# Digipogs in Jukebar

Digipogs are the in-app currency used for most user actions in Jukebar. Costs are controlled through environment variables so each deployment can tune pricing.

## Default Costs

- Queue a song: `50`
- Skip current song: `100`
- Buy one skip shield: `75`
- Start a community ban vote: `500`
- Create custom playlist: `300`
- Add song to custom playlist: `50`
- Remove song from custom playlist: `50`
- Play custom playlist: `100`
- Play teacher-allowed Spotify playlist: computed from playlist size

## Discounts and Bypass Rules

- Leaderboard discounts apply to normal song queue purchases:
  - 1st place: `-10`
  - 2nd place: `-5`
  - 3rd place: `-3`
- Owners can perform paid actions without Digipog charges.
- Anonymous mode allows queueing without leaderboard attribution, but payment logic still applies unless bypassed by owner status.

## Payment Flow

1. User starts a paid action (queue, skip, shield, playlist action, or vote start).
2. Jukebar verifies required user context and calculates cost.
3. Formbar PIN-confirmed transfer is processed.
4. Action is executed (or rolled back with refund if upstream operation fails).
5. Transaction metadata is saved for teacher review.

## Operational Notes

- Skip shields are consumable and block skip attempts one-for-one.
- Community ban votes require at least 5 online users before vote creation.
- Teachers can inspect user transaction history from teacher tooling.
# Digipogs in Jukebar

Digipogs are the formbar currency used for most user actions in Jukebar. Costs are controlled through environment variables so each deployment can tune pricing.

## Default Costs

- Queue a song: `50`
- Skip current song: `100`
- Buy one skip shield: `75`
- Start a community ban vote: `500`
- Create custom playlist: `300`
- Add song to custom playlist: `50`
- Remove song from custom playlist: `50`
- Play custom playlist: `100`
- Play teacher-allowed Spotify playlist: computed from playlist size

## Discounts and Bypass Rules

- Leaderboard discounts apply to normal song queue purchases:
  - 1st place: `-10`
  - 2nd place: `-5`
  - 3rd place: `-3`
- Owners can perform paid actions without Digipog charges.
- Anonymous mode allows queueing without leaderboard attribution, but payment logic still applies unless bypassed by owner status.

## Payment Flow

1. User starts a paid action (queue, skip, shield, playlist action, or vote start).
2. Jukebar verifies required user context and calculates cost.
3. Formbar PIN-confirmed transfer is processed.
4. Action is executed (or rolled back with refund if upstream operation fails).
5. Transaction metadata is saved for teacher review.

## Operational Notes

- Skip shields are consumable and block skip attempts one-for-one.
- Community ban votes require at least 5 online users before vote creation.
- Teachers can inspect user transaction history from teacher tooling.