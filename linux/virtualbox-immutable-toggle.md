
## 3 Critical Rules for Switching (`Immutable` <-> `Normal`)
1. **Must be Powered Off:** Shut down with `poweroff` first. You cannot change disk type if the VM is in **Saved** state.
2. **Release & Reattach:** In **Virtual Media Manager** (`Ctrl + D`), change **Type**, click **Release** when prompted, then reattach the `.vdi` under **Settings > Storage > Controller: SATA**.
3. **Switch Back After Updates:** After making permanent changes in **Normal** mode, run `poweroff` and repeat the steps to set it back to **Immutable**.