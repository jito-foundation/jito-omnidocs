---
title: FAQs
subtitle: Common questions about the Maker Plugin.
---

# FAQs

**Can I pay more to go before a maker transaction?**

No. Phase 1 (maker transactions) always drains before Phase 2 (bundles + regular transactions). Higher fees or tips improve your priority within Phase 2 but cannot move work ahead of Phase 1.

**Does every BAM node run the maker plugin?**

Every node in the [BAM node registry](/bam/maker-plugin/getting-started#finding-bam-nodes) accepts maker transactions on UDP port 5012. Send to all of them, or to the node of the upcoming leader.

**Are maker transactions visible onchain?**

Yes. Maker transactions appear onchain as ordinary Solana transactions.

**Can market makers send transactions to both the Maker Priority Plugin TPU and the normal TPU?**

Yes. BAM will automatically drop transactions from the regular TPU if it was scheduled in Phase 1.

**Can I send bundles to the Maker Priority Plugin?**

No.

**Can I use v1 transactions?**

Yes. Set `compute_unit_limit` and `priority_fee_lamports` in the message header. See [Transaction format](/bam/maker-plugin/getting-started#transaction-format).

**My update landed, but not at the top of the batch. Why?**

The copy that landed probably came in through the normal TPU and competed on fees. See [Debugging](/bam/maker-plugin/debugging#landed-without-maker-priority).
