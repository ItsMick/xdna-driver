# Bug Report for amd/xdna-driver

**File at:** https://github.com/amd/xdna-driver/issues/new
**Label:** bug

---

**Title:**

```
NULL pointer dereference in aie2_cmdlist_single_execbuf / aie2_cmdlist_multi_execbuf
```

**Body:**

```markdown
## Summary

`aie2_cmdlist_single_execbuf()` and `aie2_cmdlist_multi_execbuf()` in
`aie2_message.c` pass `ctx->priv->mbox_chann` to `xdna_mailbox_send_msg()`
without checking for NULL. The sibling function `aie2_execbuf()` already has
this guard. If the mailbox channel becomes NULL (e.g. after firmware timeout
recovery), both cmdlist functions dereference a NULL pointer, causing a kernel
oops.

## Affected Code

In `aie2_execbuf()` (correct — has NULL guard):

```c
int aie2_execbuf(struct amdxdna_ctx *ctx, struct amdxdna_sched_job *job,
                 int (*notify_cb)(void *, void __iomem *, size_t))
{
    struct mailbox_channel *chann = ctx->priv->mbox_chann;
    // ...
    if (!chann)
        return -ENODEV;
    // ...
    ret = xdna_mailbox_send_msg(chann, &msg, TX_TIMEOUT);
```

In `aie2_cmdlist_single_execbuf()` and `aie2_cmdlist_multi_execbuf()` (missing guard):

```c
    struct mailbox_channel *chann = ctx->priv->mbox_chann;
    // ...
    // <-- no NULL check on chann
    // ...
    ret = xdna_mailbox_send_msg(chann, &msg, TX_TIMEOUT);  // NULL deref
```

## Suggested Fix

Add the same `if (!chann) return -ENODEV;` guard after variable declarations
in both functions, matching the existing pattern in `aie2_execbuf()`.

## How to Reproduce

Trigger a firmware timeout recovery (or any condition that sets
`ctx->priv->mbox_chann = NULL`), then dispatch a command through the
`force_cmdlist` path. The kernel will oops on the NULL pointer dereference
in `xdna_mailbox_send_msg()`.
```

---

## Notes for submitter

- File this on the **upstream** repo: `amd/xdna-driver` (not the fork)
- Once filed, note the issue number — the follow-up PR should reference it with `Fixes #NNN`
- The fix is already implemented on branch `claude/add-fast-submit-param-0jhe6` in the fork `ItsMick/xdna-driver`
- The PR should target `amd/xdna-driver` `main` branch
- AMD requires running `checkpatch.pl` before submitting (see their README contributor guidelines)
- Code owners to watch for review: @houlz0507, @maxzhen, @xdavidz
