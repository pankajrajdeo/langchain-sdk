---
title: "langsmith/smith-api/annotation_queues"
description: "Index of 14 pages and 0 subdirectories under langsmith/smith-api/annotation_queues."
category: "index"
tags: [index, langsmith, smith-api, annotation_queues]
---

# langsmith/smith-api/annotation_queues

14 pages here.

## Files

- [Add a reviewer to an annotation queue](add-a-reviewer-to-an-annotation-queue.md) - Assigns a single identity as a reviewer for the queue. Idempotent.
- [Add annotation queue items](add-annotation-queue-items.md) - Add RUN or THREAD items to a single annotation queue. RUN items require run_id unless they are created from a suggested example. THREAD items require thread_id and project_id.
- [Clear a final answer on a completed annotation queue item](clear-a-final-answer-on-a-completed-annotation-queue-item.md) - Remove the final for one rubric key. The key's answer goes back to the reviewers' majority, or null when they disagreed. Clearing a key that has no final succeeds. Also deletes the item's {key}.final...
- [Create annotation queue item status](create-annotation-queue-item-status.md) - Log the caller's reviewer status for a RUN or THREAD annotation queue item. A null status re-shows the item for this reviewer.
- [Delete annotation queue items](delete-annotation-queue-items.md) - Remove RUN or THREAD items from a single annotation queue by item ID. Both active and completed items can be removed.
- [Edit your answer on a completed annotation queue item](edit-your-answer-on-a-completed-annotation-queue-item.md) - Replace your own answer on one rubric key and update the item's agreement. Only a reviewer who completed the item can edit their answer. Multi-select keys take a list of category labels in values...
- [Get annotation queue item placement](get-annotation-queue-item-placement.md) - Resolve a RUN or THREAD item to its current review section and zero-based position for deep linking. An active item outside the caller's needs_my_review and needs_others_review, such as one dealt...
- [Get reviewers' answers on a completed annotation queue item](get-reviewers-answers-on-a-completed-annotation-queue-item.md) - For each rubric key: whether the reviewers agreed, the final if one is set, and each reviewer's answer. Reviewers are listed in the order they completed the item. Their name and email are empty when...
- [Get the annotation queue item count](get-the-annotation-queue-item-count.md) - Returns the number of annotation queue items in one status bucket. The two time windows are independent: start_time/end_time bound when an item was archived, min_start_time/max_start_time bound when...
- [List an annotation queue's reviewers and their progress](list-an-annotation-queues-reviewers-and-their-progress.md) - List a queue's reviewers with how many reviews each has waiting, how many they have completed, and when they last completed one. Includes everyone on the queue's roster and anyone else who has...
- [List annotation queue items](list-annotation-queue-items.md) - List RUN and THREAD items in a single annotation queue for one review status section, with opaque cursor pagination. Optional item_type=RUN|THREAD filters the page. Optional...
- [Remove a reviewer from an annotation queue](remove-a-reviewer-from-an-annotation-queue.md) - Unassigns an identity as a reviewer for the queue. Idempotent.
- [Set a final answer on a completed annotation queue item](set-a-final-answer-on-a-completed-annotation-queue-item.md) - Set the answer downstream uses for one rubric key when the item's reviewers disagreed. A key that already has a final can be changed even after reviewers come to agree. Multi-select keys take a list...
- [Update an annotation queue item](update-an-annotation-queue-item.md) - Partially update mutable timestamps (added_at, last_reviewed_time) for a RUN or THREAD annotation queue item. Omit a field, or pass JSON null, to leave it unchanged.
