# Telephony moved to Mero Telephony

The PBX deployment, configuration generator, prompts and host command worker now belong to [mero-telephony](https://github.com/zacmero/mero-telephony). Work from `/home/zacmero/projects/mero-telephony`. The live container is `mero-telephony-pbx`.

Use the [deployment guide](https://github.com/zacmero/mero-telephony/blob/main/lab/telephony/README.md), [operations guide](https://github.com/zacmero/mero-telephony/blob/main/docs/telephony-operations.md) and [agent handoff](https://github.com/zacmero/mero-telephony/blob/main/HANDOFF.md). Askey provisioning and raw device evidence remain in this repository; [line settings and the boundary](https://github.com/zacmero/mero-telephony/blob/main/docs/askey-line-setup.md) are documented in the product repository.

This directory retains no active Compose definition. Historical experiment commands describe the earlier deployment; do not run them from this repository.
