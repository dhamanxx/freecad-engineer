# Workflow: Modify an Existing Model

1. Inspect document and object tree.
2. Identify the feature controlling the requested geometry.
3. Determine whether the change should be made by:
   - changing a parameter
   - changing a sketch constraint
   - editing a feature
   - adding a new feature
4. Prefer changing the highest-level parameter that expresses the user's intent.
5. Recompute.
6. Check downstream features.
7. Inspect for failed dependencies.
8. Visually verify when appropriate.
9. Repair downstream topology/reference problems if caused by the change.
10. Revalidate the final model.

Do not rebuild the entire model if a clean parameter change can accomplish the task.
