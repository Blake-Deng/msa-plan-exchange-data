Disentangling Prediction and Routing Gains in Text-First Multimodal Sentiment Analysis
Zifeng Deng and Yuwen Zhang

Aggregate results for the article and supplementary material
-------------------------------------------------------------

Each CSV has a header row and uses UTF-8. The files contain counts, losses
and estimated contrasts. They omit clip and source identifiers, transcripts,
media, model weights and individual predictions. The tables can be read
independently of this archive. Row counts below exclude headers.

Splits and overlap (Table 1 and Supplementary Table 10)
  cohorts.csv (87 rows)
    Each of the four evaluation panels and 25 CH-SIMS v1 rotations has
    train, valid and test rows. The columns n and sources count clips and
    distinct sources. For MELD, a source is a season and episode pair.
  source_audit.csv (7 rows)
    Shared sources and Shared MD5 count overlap between the test split
    and the union of the training and validation splits. Rows marked
    audit describe the original splits before exclusions or regrouping.

CH-SIMS v2-S
  crossover.csv (4 rows, Tables 2 and 4)
    F denotes frozen weights and A denotes LoRA adaptation. In FF, FA,
    AF and AA the first letter selects the predictor and the second
    selects the plan. FT and AT are the two text-only losses. Each plan
    makes 144 requests out of 577 clips. Overlap counts clips selected by
    both plans. Same counts shared requests with the same media action.
    The fields reader and assignment give G_pred and G_plan. The field
    gap gives G_pred minus G_plan. The assignment_on_F and assignment_on_A
    fields hold the gains from changing the plan at each fixed predictor.
  decomposition.csv (8 rows, Table 5)
    The three parts of the gain over text (dT) are uniform_gain, recipients
    and tiers. The last two sum to the gain over uniform allocation (dU).
    The difference column gives recipients minus tiers. RC is the loss
    after randomizing media types among the selected clips.
  actions.csv (8 rows, Figure 2 and Appendix D)
    Each row gives a plan, its penalty beta and the action counts.
  actions_crossed.csv (50 rows, Figure 2 and Appendix J.1)
    Frozen and adapted give the action codes before and after adaptation.
    For Omni, 0 = text, 1 = audio, 2 = two frames, 3 = audio and 16 frames.
    For VL, 0 = text, 1 = two frames, 2 = 16 frames.
  plan_changes.csv (4 rows, Supplementary Table 23)
    Added means text to media, dropped means media to text and changed
    means one media type to another. Unchanged clips either keep a media
    action (n_same) or retain text (n_text). For each predictor, the
    contribution is the sum of absolute errors under the frozen plan
    minus the sum under the adapted plan on that subset, divided by 577.
    F_net = FF - FA and A_net = AF - AA. The three signed contributions
    sum to the corresponding net gain before rounding.

MOSEI
  paired_components.csv (4 rows, Figure 4 and Appendix B.1)
    The groups A, B, C and D correspond to both, omni_only, deberta_only
    and neither. The own and text columns give the contributions to the
    gains over Omni text and DeBERTa text, respectively, over 4,659 clips.
  replication.csv (1 row, Appendix B.1)
    The swap fields give gains from matched audio at three donor offsets.
    The remaining contrasts refer to the repeat run. The suffix own
    denotes Omni text and text denotes DeBERTa. dX is the gain over
    mismatched audio.
  audio_groups.csv (5 rows, Supplementary Table 24)
    The three MAE columns are within-group means on the original run.
    Multiply the text MAE minus the audio MAE by clips / 4659 to obtain
    each gain. Sources can occur in more than one group. Largest_source
    is the largest count from one source within the row. Repeat_clips
    counts repeat group membership and retained counts clips in the same
    group in both runs. The All row counts all 1,164 requests and all
    1,122 unchanged group assignments. The beats_offset columns count
    clips on which matched audio gives lower error than each mismatch.
    Beats_all_swaps counts their intersection.

In model readouts, adjusted denotes the prior correction. In interval
columns, lo and hi give pointwise limits and adj_lo and adj_hi give
multiplicity-adjusted limits. See Appendix E for the resampling families.
The gap_sensitivity limits use all 52 contrasts. The two files for Appendix J
give descriptive summaries calculated from the saved errors and decisions.
They do not contain new confidence intervals.
