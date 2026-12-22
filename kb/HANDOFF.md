# Handoff

<!-- xs-status:start -->
Pipeline status (generated 2026-10-18T17:49:52.180364+00:00):

- **identity**: done
- **research**: done
- **assets**: done
- **spec**: done
- **template**: done
- **content**: done
- **reconstruct**: done
- **backend**: done
- **refine**: done
- **build**: done
- **first-publish**: done
- **first-live-slack**: done
- **infra**: done
- **review**: done
- **fixes**: done
- **recheck**: done
- **deploy**: done
- **delivery**: done
- **final-handoff**: todo: current task requires a valid receipt; overall stage acceptance requires its completed checkpoint
<!-- xs-status:end -->

## Current state

Workflow: server-first (default), full endpoint. Production https://galleriadeli.xsolutionsmd.com, Derek https://d-galleriadeli.xsolutionsmd.com and Abdul https://a-galleriadeli.xsolutionsmd.com are verified at reviewed application revision `057069e2484dacf4c806d314e4fa00bff93936c8`. Repository: https://github.com/xsolutionsmd/galleria-deli. Final handoff documentation changes no application, runtime, server, configuration or workflow input. The final documentation release revision must be compared with each branch head and live `/version.json`; do not infer it from the reviewed application SHA.

Independent live recheck passed 38 current cases with zero failed/blocked cases and no unresolved findings. Actual desktop/mobile checks cover all four routes, both previews, narrow widths, card/control containment, keyboard focus, reduced motion, trusted emulated touch and true JavaScript-off navigation. Final verification again returned200 for all 12 environment/page combinations and confirmed the same source inputs. Browser-emulated touch is not a physical-device test; native zoom is not claimed. The earlier transient TLS timeout did not recur during these checks; its root cause/geographic extent remain unknown. No host or network repair is claimed.

## Delivery and media

The complete official/planned/rendered menu reconciles 54/54 named rows in ten categories. Nine confirmed dish photographs are rendered and 45 rows are text-only. The private library retains 15 matches (11 confirmed, four likely) and 39 explicit photo gaps, including all three Korean rice bowls. Four likely matches remain unused. No substitute dish, invented package, online checkout, submission form, email or catering lead time was added. Call and address-matched Maps destinations remain the verified customer actions.

Seventeen originals passed hash verification. Nine originals supply twelve shipped WebP derivatives totaling 656,926 bytes. The public provenance and placement maps remain `app/public/assets/provenance.json` and `app/src/photos.json`; the authoritative private index, CSV and gallery now record actual rendered use. All nine source families were checked once with their honest bounded coverage/access limits. See `media.md`.

The current library package was sent once to the established team recipient/channel and read back after reload; the downloaded file's exact 1,783,999 bytes and SHA256 match the original package. Final site/preview/repository/directory links and review/coverage limitations were sent as a reply to the original announcement and verified after reload. First-live, final, media and unchanged-directory receipts remain separate in the private project record. The directory already contained the three correct URLs; no shared edit was made.

## Coordinator checkpoint and next action

Identity through independent recheck are accepted. Sol reconstructed the populated four-page frontend from Francis Deli; Claude's completed refinements were preserved after evidenced quota exhaustion, then Astra completed the checked handoff after the old writer stopped. Ordinary browser/devtools reference inspection is the accepted fallback when REA is unavailable; no further helper retry or waiver is required. The reference itself mixes photo/text menu cards, so no final Derek-only photo variation is required. Keep the same accepted design on all three branches.

Infrastructure retains independent managed stacks, public packages, branch-restricted environments, protected-main checks and enabled updaters. Source/verification/media delivery are prepared for final coordinator inspection. Coordinator acceptance follows the final protected documentation source sync and post-last-push verification of actual environment revisions and meaningful source parity. The private task remains the authoritative acceptance record; do not mark overall completion from this public checkpoint alone. Temporary batch release serialization applies before any deployment-triggering push or merge.

## Cleanup and remaining limits

The local 4391 listener had already exited. Exact disposable `app/node_modules`, `app/dist` and the downloaded package verification copy were recycled: 24,957,188 bytes with three recovery entries verified; zero disk space freed by recycling and the Bin was not emptied. No Galleria disposable Docker containers/images remain. Earlier scoped runtime/rehearsal/staging cleanup is retained in private evidence. Preserve unrelated active work and standing VoiceVault/Budgie resources.

Retain source, originals, current package and review/delivery evidence for maintenance; recheck when superseded by an accepted update or owner retirement. Retain active remote stacks and current/recovery images under the installed current-plus-two/24-hour-grace policy; recheck on the next successful release/normal retention pass. No shared-host cleanup or configuration change was made.

Menu prices remain the official site's published values. Weekly hours are sourced; holidays and the historical Google next-opening discrepancy remain unknown. Catering packages/minimums/lead times, an online ordering provider and a published email remain unverified. No sale, client approval, outreach or recipient download/opening is inferred.

## December 22, 2026 hosting

The Roost preview is https://galleriadeli-sandbox.xsolutionsmd.com. The dev branch stays in Git with its separate work. The hosting change is limited to disabling its runtime in `ops.yaml`. Check both sites after release.

## December 22, 2026 runtime revision

The final image now passes its build revision to the existing entrypoint. Roost still supplies GIT_SHA first. Verify the exact commit at /version.json in the container check and again on the live site. Site content and preview settings are unchanged.
