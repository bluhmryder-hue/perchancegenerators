// ============================================================
// HANDOFF: auto-tagger is FINISHED and FROZEN (2026-12-28).
// Do NOT modify tagger files unless the owner says
// "change the tagger". Owner cannot relay context —
// read the HANDOFF NOTE at the top of src/README.md first.
// ============================================================

$meta
  title = Image Identifier & Auto-Tagger
  shortTitle = Auto-Tagger
  description = Uncensored image recognition, perceptual image identifiers, and booru-grade auto-tagging with persistent library and multi-site tag export.
  tags = image, tagging, auto-tag, booru, vision, identifier, nsfw, uncensored
  header
    mode = minimal
$meta
  title = 
  description = 
  tags = 
aiTextPlugin      = {import:ai-text-plugin}
textToImagePlugin = {import:text-to-image-plugin}
uploadPlugin      = {import:upload-plugin}
superFetch        = {import:super-fetch-plugin}

generateText = {import:ai-text-plugin}
kv = {import:kv-plugin}

// High-level defaults (editable here or in the in-app Settings panel)
taggerConfig
  autoRecall = true
  similarityThreshold = 88
  passes = 4
  maxTags = 60
  minConfidence = 1
  strictUncensored = true
  exportPreset = danbooru

// Tag → Image tab (separate feature; tagger above unchanged)
generateImage = {import:text-to-image-plugin}
