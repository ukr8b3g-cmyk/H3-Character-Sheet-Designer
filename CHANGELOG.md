# v1.5.5

Use the selected screen direction consistently in profile and three-quarter prompts, layout data, and view help.

# v1.5.4

Add a six-expression sheet to MiniMax H3 Image and P-H3. Both nodes support editing and resetting each portrait prompt in a three-column, two-row picker. The six defaults end in `expression.`. The workflow installation notes link to this package.

# v1.5.3

- Add Short skirt · match reference hem to MiniMax H3 Image. For guided 13-view sheets, use the guide's full-body framing and match the separate skirt's hem to the reference.
- Verify all three test references in ComfyUI_W at 3968 × 1024 and seed 42. The short skirt reached thigh length with a 3–4 px change in full-body height. The Skirt / robe and Pants controls matched their earlier outputs pixel for pixel.

# v1.5.2

- Describe panel positions in plain language for P-H3's guided 13-view sheets to reduce captions copied from the prompt.
- Preserve referenced headwear across the nine character views, give the top portraits more headroom, and guide the rear portrait with a pale slot and a headwear instruction. [Issue #10](https://github.com/ukr8b3g-cmyk/H3-Character-Sheet-Designer/issues/10)

# v1.5.1

- Honor the selected rendering style in MiniMax H3 Image and P-H3 without also requesting the reference image’s style.
- Instruct the model to ignore dedicated references for appearance changes when their assigned part is absent from the selected views.
- Match P-H3 node help and preview input names to the bundled workflow’s actual conditioning inputs.
- Match P-H3 UNET and LoRA download metadata to the selected model paths.

# v1.5.0

Arrange Head · 6 views in three columns and two rows for MiniMax H3 Image and P-H3. Both use the same guide and Head 6 prompt at matching dimensions, screen-facing direction labels, and additional top-row headroom in Layout Image mode. Both current nodes display v1.5.0. Both bundled workflows retain their existing names and wiring. See the [older-version installation steps](README.md#install-an-older-version) for the original layout.

# v1.4.5

Refine the 11-view MiniMax H3 Image prompt in no-clothing mode. With Layout Image on and an edited full-body side prompt, the prompt assigns each portrait to its slot and requests white gaps between views. The shared reference stance applies only to unedited full-body views. See the [release notes](docs/releases/v1.4.5.md).

# v1.4.4

Add **No clothing · natural body surface** to MiniMax H3 Image and P-H3 v1.3. With Layout Image off, preserve the reference stance in the MiniMax full-body side view and reserve a column for P-H3 hand and foot close-ups in the 11-view layout. See the [release notes](docs/releases/v1.4.4.md).

# v1.4.3

Widen the full-body guide panels and add headroom for MiniMax H3 Image Standard 5 views in Auto size with Layout Image enabled. See the [release notes](docs/releases/v1.4.3.md).

# v1.4.2

Fix dropdown selections being reset by a workflow save or undo snapshot. Includes both templates with the external seed wiring already fixed on main. See the [release notes](docs/releases/v1.4.2.md).

# v1.4.1

MiniMax H3 Image now resolves conflicting default instructions for bare hands and no shoes, states part reference priority, and requests a white gap when only hands and footwear are selected with Layout Image OFF. See the [release notes](docs/releases/v1.4.1.md).

# v1.4.0 — 2026-11-11

Dedicated MiniMax H3 Image node and template, High detail default, four Auto resolutions, and coordinate-free single- and 13-view prompts. See the [release notes](docs/releases/v1.4.0.md).

# v1.3.1 — 2026-11-10

Editable per-view H3 base prompts, Apply/Reset, blank overrides, validation and workflow persistence. Existing node names, workflows, references and sockets preserved. See README for validation and remaining model limitations.

# What's New / Changelog

## v1.3.0

- Add the V1.3 node; keep previous v1.2.2 Reference13. Remove older menu registrations while retaining historical files/releases.
- Align MOSS presets and add seven views: portraits left, bodies center, hands/feet far right.
- Share the guide/layout between ON and OFF; OFF still passes no guide image. Reduce margins and enlarge Auto body columns for requested height; Auto width/time/VRAM can increase.
- Compact UI, Settings tab, Worn switch removal and clothing shape Auto retained.
- Small clothing/all-13 prompt adjustments: extraction / No human / flat, scoped to clothing panels. No major general quality improvement is claimed; human remnants, missing/duplicate views and outfit/body confusion remain possible.
- Add supplied v1.3 subgraph template with Hybrid V4, H3 INT8 TE and Pika Ref2VA. Preserve node titles; document both Pika LoRA URLs.
- Preserve four-image pass-through and eight outputs. No new LLM, TE generation or hard regional prompt separation.

### 日本語
v1.3ノード／テンプレート、MOSS準拠プリセットと7面、共通ガイド、余白・全身列、UIを更新。衣装・13面は小修正で、大幅改善は未確認。前版Reference13と旧ファイル／Releaseを保持。Auto幅増加の時間・VRAM負荷等をREADMEへ明記。詳細は[リリースノート](docs/releases/v1.3.0.md)。


## v1.2.2

- Fix stale part and numeric drafts after successful Apply JSON in standard and Reference13 UIs.
- Preserve invalid input, IME behavior, existing UI, node contracts, saved states and workflows.
- Add 14 DOM regressions; CPU 157 and JavaScript/DOM 108 pass locally.
- 通常版・Reference13版のApply JSON後の下書き同期を修正。既存UI・保存互換性を維持。

## v1.2.1

- Align dedicated Reference13 roles with scoped retention, panel instructions and priority.
- Validate Batch Out previews against real individual outputs.
- Add Reference13 DOM serialization/lifecycle and CPU/JS boundary regressions.
- Preserve existing node IDs, state schemas, workflows and runtime dependencies.

## v1.2.0

### Added
- Reference13 node: 13 selectable views and up to four same-character images.
- Reference-relative clothing, worn/garment-only, hand and footwear choices with scoped part directives.
- Four-image GUI template with external RandomNoise and accessible fixed/randomize control.
- Multi Reference and Reference V1.1 workflows, including V1.1 independent-view Batch Out and adaptive Manual layout.

### Compatibility
- Retain all four previous node IDs and existing workflow files. No automatic replacement or deletion.
- Reference13 reads legacy schema 1/2 states. Reference13 schema 3 is separate from Multi Reference schema 3.
- Image port ordering, true Layout OFF bypass and existing model choices are preserved.
- Preserve upstream LICENSE, NOTICE.md and Comfy Registry PublisherId.

### Known limits
- Layout OFF uses text instructions, not a hard geometry constraint. Clothing crops, panel count and detail placement may vary.
- The experimental 2:3 clothing regions were reverted. The prior full-height allocation is retained.
- No general GPU-quality, speed, VRAM or cross-model success claim is made.

### 日本語
Reference13と4画像テンプレートを追加します。Seed固定／ランダム化はサブグラフ外から操作できます。旧4ノードと旧ワークフローは残します。互換性は旧ノードでの継続利用であり、新旧の無変更の置き換えを意味しません。Layout OFFでの衣装・全13ビューの制約は残ります。

## Previous versions

The original Designer and Reference workflows remain bundled. Local Multi Reference and Reference V1.1 work is included in this release; no separate published v1.1.0 release is asserted here. Existing tags, releases and assets must be retained when publishing a new version.
