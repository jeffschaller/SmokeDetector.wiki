Python's requests library has logic for "if not response" that returns "false" for all 4xx and 5xx HTTP codes, including 404.

The CI testing calls test_approve() which calls `assert chatcommands.approve(8888, original_msg=msg) == "Cannot connect to GitHub API"` (for a non-existent PR), so the test/wrapper needs to be updated at the same time.
What does: `m.setattr("requests.get", lambda *args, **kwargs: None)` do?

look for / watch all the places that call approve()