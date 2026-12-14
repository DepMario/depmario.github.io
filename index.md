---
layout: default
title: DREAM Project Site
image: https://depmarioa.github.io/images/bstockimg.jpg
---

* TOC
{:toc}

## About Me
![Me]({{https://depmarioa.github.io}}/images/myprof2.jpg)

I'm Mario Alvarado and I'm currently a Master's Student in Computer Science. I have a B.S. in Chemistry and was an inorganic Chemist for the government before I made the switch to Computer Science. Before that, I was in a Biochemistry research lab at my alma mater. I helped develop a method to determine the best matrix for MALDI to use on a brain section of the NPC2 mouse for the spatial mapping of lipids produced from the brain. I also started a neural cell line of these NPC2 mice for neural protein production. I eventually hope to combine my fields in chemistry, biochemistry, and computer science together. I now study at DePaul University and I am planning to graduate in the fall of 2022.

 
[**Email: malvar72@depaul.edu**](mailto:malvar72@depaul.edu)

## About My Advisor
![Professor]({{https://depmarioa.github.io}}/images/photoIDProf.png)

**Thiru Ramaraj**

Thiru Ramaraj is an Assistant Professor at the School of Computing at DePaul University. Professor Ramaraj's area of focus is mainly on Computational Biology and Applied Bioinformatics. Beforehand, he worked as a Bioinformatics Research Scientist at the National Center for Genome Resources.

[**Homepage**](https://tramaraj.github.io/)

## About My Project
![]({{page.image|relative_url}})

My Project is mainly focusing on image processing. In collaboration with a group from Rush University, we plan to automate the labeling process of key features in brain scans. There are thousands of brain scans, and the group must manually find and label them. The group will provide us with a sample data set of the brain scans (both labeled and unlabeled) and will use the dataset as the foundation for the automated process. 

[My Final Report](files/finalreport.pdf)

## My Blog

[My Blog](blog.html)

<!DOCTYPE html>
<html><head><meta charset="utf-8"><title>Depths of Styx</title>
<style>html,body{margin:0;height:100%;background:#000;overflow:hidden;display:flex;align-items:center;justify-content:center}
#w{position:relative}canvas{display:block;image-rendering:pixelated;image-rendering:crisp-edges;cursor:crosshair}#u{position:absolute;left:0;top:0;pointer-events:none}</style></head>
<body><div id="w"><canvas id="c" width="480" height="270"></canvas><canvas id="u" width="320" height="180"></canvas></div>
<!-- Approved art-pack source files (Ashbound + Stygian Blade pack v0.2), embedded byte-for-byte; parsed by SRCJ() -->
<script type="application/json" id="stx_ashbound_legs_hip_base.manifest.json">{
  "id": "ashbound_legs_hip",
  "variant": "base",
  "palette": "styx-v2",
  "slice": [
    24,
    24
  ],
  "slices": 9,
  "frames": 1,
  "pivot": [
    12,
    12
  ],
  "facing": "+x",
  "density": 1.5,
  "footprintUnits": 10.0,
  "tiers": [
    0,
    8
  ],
  "engineShade": false,
  "parent": "world",
  "anchor": [
    0,
    0
  ],
  "notes": "Ashbound modular lower-body root, global tiers z0-8. Boots z0-2; greaves z3-5; thighs/pelvis z6-8. +X forward/right of cell; larger image Y is actor right. Pivot [12,12] is the CENTER of pixel (12,12) per Phase 1A lock; viewer rotates around this pixel-center. Toe caps face +X; weapon, torso, arms, head and mantle are separate. Exact indexed colors, no baked directional lighting, shadow, engine shading, or effects."
}
</script>
<script type="application/json" id="stx_ashbound_torso_base.manifest.json">{
  "id": "ashbound_torso",
  "variant": "base",
  "palette": "styx-v2",
  "slice": [
    24,
    24
  ],
  "slices": 5,
  "frames": 1,
  "pivot": [
    12,
    12
  ],
  "facing": "+x",
  "density": 1.5,
  "footprintUnits": 10.0,
  "tiers": [
    9,
    13
  ],
  "engineShade": false,
  "parent": "ashbound_legs_hip",
  "anchor": [
    0,
    0
  ],
  "notes": "Top-down cross-sections, lowest=global z9 and highest=z13, matching approved legs_hip v0.2. Pivot (12,12) is pixel centre. Upper left (-Y) bronze shoulder guard intentionally larger; small +Y arm socket. Cyan pixels on +X chest surface; stays separate from head/arms/weapon. No implicit pitch or roll. For mantle z4-13, keep rear at x<=5 or offset sideways to clear approved tasset rear x=6. Arm anchors on torso relative to pivot: right (0,+6) and left (0,-6), units are pixel offsets (do not turn these into absolute atlas coords)."
}
</script>
<script type="application/json" id="stx_ashbound_head_crest_base.manifest.json">{
  "id": "ashbound_head_crest",
  "variant": "base",
  "palette": "styx-v2",
  "slice": [
    16,
    16
  ],
  "slices": 4,
  "frames": 1,
  "pivot": [
    8,
    8
  ],
  "facing": "+x",
  "density": 1.5,
  "footprintUnits": 6.67,
  "tiers": [
    14,
    17
  ],
  "engineShade": false,
  "parent": "ashbound_torso",
  "anchor": [
    0,
    0
  ],
  "notes": "Ashbound split wine-red helmet crest and ivory funerary mask. Authored +X. Neck pivot is CENTRE of pixel (8,8); attached to torso pivot via pixel-offset anchor [0,0]. Global tiers z14-z17; local slice 0 is z14, leftmost. Top-down cross sections, no full-body frames; crest uses reserved-safe wine IDs 12/13 (not danger red 14). Helmet shell on z15-16, broken red twin fronds on z17. No glow, ground shadow, or engine shading. Approved legs_hip v0.2 and torso v0.1 unchanged."
}
</script>
<script type="application/json" id="stx_ashbound_arm_left_base.manifest.json">{
  "id": "ashbound_arm_left",
  "variant": "base",
  "palette": "styx-v2",
  "slice": [
    16,
    16
  ],
  "slices": 3,
  "frames": 1,
  "pivot": [
    4,
    8
  ],
  "facing": "+x",
  "density": 1.5,
  "footprintUnits": 6.67,
  "tiers": [
    10,
    12
  ],
  "engineShade": false,
  "parent": "ashbound_torso",
  "anchor": [
    0,
    -6
  ],
  "notes": "Off-weapon arm (-Y). On global z12, bronze shoulder-guard clearance is strict: local top slice only occupies areas mapping to torso x12-14,y9-10 and x18-20,y5-7, leaving the real z12 -Y guard unobscured. Three global tiers 10,11,12; part-local slice 0 is global tier 10; authored as true top-down sprite-stack cross-sections. No hit flash, lighting FX, or ground shadow. Shoulder pivot means pixel centre of (4,8), not edge. Rest pose only; future animation uses yaw keyframes and optional new part stacks for pitch."
}
</script>
<script type="application/json" id="stx_ashbound_arm_right_socket_manifest_proposed_v02.json">{
  "id": "ashbound_arm_right",
  "variant": "base",
  "palette": "styx-v2",
  "slice": [
    16,
    16
  ],
  "slices": 3,
  "frames": 1,
  "pivot": [
    4,
    8
  ],
  "facing": "+x",
  "density": 1.5,
  "footprintUnits": 7.33,
  "tiers": [
    10,
    12
  ],
  "engineShade": false,
  "parent": "ashbound_torso",
  "anchor": [
    0,
    6
  ],
  "notes": "Weapon-hand (+Y) forearm extends along +X. Shoulder is centre of local pixel (4,8). Recommended *provisional* palm centre is local (12,8), offset [8,0] from shoulder pivot in the arm coordinate frame; confirm when creating the blade. Three global tiers 10,11,12; part-local slice 0 is global tier 10; authored as true top-down sprite-stack cross-sections. No hit flash, lighting FX, or ground shadow. Shoulder pivot means pixel centre of (4,8), not edge. Rest pose only; future animation uses yaw keyframes and optional new part stacks for pitch. Metadata-only proposed v0.2 addition: palm socket [12,8,11] approved by Claude Phase 1D; atlas PNG unchanged.",
  "sockets": {
    "palm": [
      12,
      8,
      11
    ]
  }
}
</script>
<script type="application/json" id="stx_ashbound_mantle_base_manifest.json">{
  "id": "ashbound_mantle",
  "variant": "base",
  "palette": "styx-v2",
  "slice": [
    24,
    24
  ],
  "slices": 10,
  "frames": 1,
  "pivot": [
    12,
    12
  ],
  "facing": "+x",
  "density": 1.5,
  "footprintUnits": 10.0,
  "tiers": [
    4,
    13
  ],
  "engineShade": false,
  "parent": "ashbound_torso",
  "anchor": [
    0,
    0
  ],
  "layering": "before body parts on each global tier",
  "notes": "Weapon-side (+Y) split wine mantle, trails to -X; z4..8 opaque pixels x<=5 clear tassets at x6; z9..13 uses back edge x6 and z13 bronze clasp x7 bridges to torso x8. Pivot is center of pixel (12,12). No separate shadow or danger-red glow."
}
</script>
<script type="application/json" id="stx_ashbound_blade_level_32x8_s3.manifest.json">{
  "id": "ashbound_blade",
  "variant": "level",
  "palette": "styx-v2",
  "slice": [
    32,
    8
  ],
  "slices": 3,
  "frames": 1,
  "pivot": [
    4,
    4
  ],
  "facing": "+x",
  "density": 1.5,
  "footprintUnits": 21.33,
  "tiers": [
    10,
    12
  ],
  "engineShade": false,
  "parent": "ashbound_arm_right",
  "anchor": [
    8,
    0
  ],
  "parentSocket": "palm",
  "parentSocketLocal": [
    12,
    8,
    11
  ],
  "socketTier": 11,
  "gripTier": 11,
  "notes": "Stygian Blade level pose v0.2, corrected short hilt: z11 grip x3–5 on row4, crossguard x6–7, blade body x8–28/29 in longest slices; only the middle slice carries the hand grip and compact pommel. Pommel x2–3 preserves the mandatory two transparent left-margin pixels (x1–2 would breach spec). Tip extents unchanged; 3-row blade around row4; no danger-red. Parent-relative anchor [8,0] and grip pixel (4,4) at global z11 unchanged."
}
</script>
<script type="application/json" id="stx_ashbound_blade_raised_32x8_s3.manifest.json">{
  "id": "ashbound_blade",
  "variant": "raised",
  "palette": "styx-v2",
  "slice": [
    32,
    8
  ],
  "slices": 3,
  "frames": 1,
  "pivot": [
    4,
    4
  ],
  "facing": "+x",
  "density": 1.5,
  "footprintUnits": 21.33,
  "tiers": [
    10,
    12
  ],
  "engineShade": false,
  "parent": "ashbound_arm_right",
  "anchor": [
    8,
    0
  ],
  "parentSocket": "palm",
  "parentSocketLocal": [
    12,
    8,
    11
  ],
  "socketTier": 11,
  "gripTier": 11,
  "notes": "Stygian Blade raised pose v0.2, corrected short hilt: z11 grip x3–5 on row4, crossguard x6–7, blade body x8–28/29 in longest slices; only the middle slice carries the hand grip and compact pommel. Pommel x2–3 preserves the mandatory two transparent left-margin pixels (x1–2 would breach spec). Tip extents unchanged; 3-row blade around row4; no danger-red. Parent-relative anchor [8,0] and grip pixel (4,4) at global z11 unchanged."
}
</script>
<script type="application/json" id="stx_ashbound_blade_low_32x8_s3.manifest.json">{
  "id": "ashbound_blade",
  "variant": "low",
  "palette": "styx-v2",
  "slice": [
    32,
    8
  ],
  "slices": 3,
  "frames": 1,
  "pivot": [
    4,
    4
  ],
  "facing": "+x",
  "density": 1.5,
  "footprintUnits": 21.33,
  "tiers": [
    10,
    12
  ],
  "engineShade": false,
  "parent": "ashbound_arm_right",
  "anchor": [
    8,
    0
  ],
  "parentSocket": "palm",
  "parentSocketLocal": [
    12,
    8,
    11
  ],
  "socketTier": 11,
  "gripTier": 11,
  "notes": "Stygian Blade low pose v0.2, corrected short hilt: z11 grip x3–5 on row4, crossguard x6–7, blade body x8–28/29 in longest slices; only the middle slice carries the hand grip and compact pommel. Pommel x2–3 preserves the mandatory two transparent left-margin pixels (x1–2 would breach spec). Tip extents unchanged; 3-row blade around row4; no danger-red. Parent-relative anchor [8,0] and grip pixel (4,4) at global z11 unchanged."
}
</script>
<script type="application/json" id="stx_ashbound_blade_animations_v02.json">{
  "id": "ashbound_stygian_blade_minimum_player_animation_v02",
  "spec": "Technical Art Asset Specification v1.1",
  "palette": "styx-v2",
  "density": 1.5,
  "rigRoot": "ashbound_legs_hip",
  "animationTimeUnit": "milliseconds",
  "yawConvention": "degrees clockwise in image coordinates; angles relative to parent",
  "channels": [
    "yaw",
    "x",
    "y",
    "z",
    "pose",
    "ease"
  ],
  "trackConvention": "Track keys are exact asset IDs; maps v1 example aliases: body -> ashbound_torso, head -> ashbound_head_crest, armR -> ashbound_arm_right, armL -> ashbound_arm_left, blade -> ashbound_blade.",
  "poseVariants": {
    "ashbound_blade": [
      "level",
      "raised",
      "low"
    ]
  },
  "rigConstraints": {
    "headYawClampDeg": [
      -45,
      45
    ],
    "leftArmTierRule": "For z>=12 draw ashbound_arm_left before ashbound_torso, preserving the left shoulder guard",
    "mantleDrawOrder": "first within each global tier",
    "mantleYawRule": "legs_yaw + 0.5 * (torso_absolute_yaw - legs_yaw)",
    "rightPalmSocketLocal": [
      12,
      8,
      11
    ],
    "weaponGripLocal": [
      4,
      4,
      11
    ],
    "weaponYawFollowsRightArm": true,
    "armSocketOffsetsInTorsoPixels": {
      "left": [
        0,
        -6
      ],
      "right": [
        0,
        6
      ]
    }
  },
  "eventsPolicy": "Hit events retain Phase 0 timing: light1/2/3 and special t=0ms, heavy t=400ms. contactMs is the visual aim-line crossing, followThroughMs is a later motion extremum; neither retimes damage. During hit-stop Claude engine holds the contact pose (presentation only).",
  "animations": [
    {
      "anim": "blade_idle",
      "durationMs": 800,
      "loop": true,
      "events": [],
      "tracks": {
        "ashbound_legs_hip": [
          [
            0,
            {
              "z": 0
            }
          ],
          [
            400,
            {
              "z": 0
            }
          ],
          [
            800,
            {
              "z": 0
            }
          ]
        ],
        "ashbound_torso": [
          [
            0,
            {
              "yaw": -2
            }
          ],
          [
            400,
            {
              "yaw": 2,
              "ease": "inout"
            }
          ],
          [
            800,
            {
              "yaw": -2,
              "ease": "inout"
            }
          ]
        ],
        "ashbound_arm_right": [
          [
            0,
            {
              "yaw": 5
            }
          ],
          [
            400,
            {
              "yaw": -3,
              "ease": "inout"
            }
          ],
          [
            800,
            {
              "yaw": 5,
              "ease": "inout"
            }
          ]
        ],
        "ashbound_arm_left": [
          [
            0,
            {
              "yaw": -3
            }
          ],
          [
            400,
            {
              "yaw": 5,
              "ease": "inout"
            }
          ],
          [
            800,
            {
              "yaw": -3,
              "ease": "inout"
            }
          ]
        ],
        "ashbound_blade": [
          [
            0,
            {
              "pose": "level"
            }
          ]
        ],
        "ashbound_head_crest": [
          [
            0,
            {
              "yaw": 0
            }
          ]
        ]
      },
      "notes": "Quiet sword-ready stance. No attack events. Mantle yaw follows cloth-lag rig policy, not a separate baked animation."
    },
    {
      "anim": "blade_move",
      "durationMs": 500,
      "loop": true,
      "events": [],
      "tracks": {
        "ashbound_legs_hip": [
          [
            0,
            {
              "z": 0,
              "x": 0
            }
          ],
          [
            125,
            {
              "z": 1,
              "x": 1,
              "ease": "out"
            }
          ],
          [
            250,
            {
              "z": 0,
              "x": 0
            }
          ],
          [
            375,
            {
              "z": 1,
              "x": -1,
              "ease": "out"
            }
          ],
          [
            500,
            {
              "z": 0,
              "x": 0
            }
          ]
        ],
        "ashbound_torso": [
          [
            0,
            {
              "yaw": -5
            }
          ],
          [
            250,
            {
              "yaw": 5,
              "ease": "inout"
            }
          ],
          [
            500,
            {
              "yaw": -5,
              "ease": "inout"
            }
          ]
        ],
        "ashbound_arm_left": [
          [
            0,
            {
              "yaw": 14
            }
          ],
          [
            250,
            {
              "yaw": -14,
              "ease": "inout"
            }
          ],
          [
            500,
            {
              "yaw": 14,
              "ease": "inout"
            }
          ]
        ],
        "ashbound_arm_right": [
          [
            0,
            {
              "yaw": -9
            }
          ],
          [
            250,
            {
              "yaw": 9,
              "ease": "inout"
            }
          ],
          [
            500,
            {
              "yaw": -9,
              "ease": "inout"
            }
          ]
        ],
        "ashbound_head_crest": [
          [
            0,
            {
              "yaw": 3
            }
          ],
          [
            250,
            {
              "yaw": -3,
              "ease": "inout"
            }
          ],
          [
            500,
            {
              "yaw": 3,
              "ease": "inout"
            }
          ]
        ],
        "ashbound_blade": [
          [
            0,
            {
              "pose": "level"
            }
          ]
        ]
      },
      "notes": "Art-only stepping/bob with one shared legs stack; no individual foot bones. Root displacement/move speed remain gameplay-controlled."
    },
    {
      "anim": "blade_light1",
      "durationMs": 240,
      "loop": false,
      "events": [
        {
          "t": 0,
          "type": "hit"
        }
      ],
      "tracks": {
        "ashbound_torso": [
          [
            0,
            {
              "yaw": -12
            }
          ],
          [
            67,
            {
              "yaw": 18,
              "ease": "out"
            }
          ],
          [
            150,
            {
              "yaw": 10
            }
          ],
          [
            240,
            {
              "yaw": 0
            }
          ]
        ],
        "ashbound_arm_right": [
          [
            0,
            {
              "yaw": -72
            }
          ],
          [
            67,
            {
              "yaw": 42,
              "ease": "out"
            }
          ],
          [
            150,
            {
              "yaw": 62
            }
          ],
          [
            240,
            {
              "yaw": 15
            }
          ]
        ],
        "ashbound_arm_left": [
          [
            0,
            {
              "yaw": 15
            }
          ],
          [
            67,
            {
              "yaw": -12
            }
          ],
          [
            240,
            {
              "yaw": 0
            }
          ]
        ],
        "ashbound_blade": [
          [
            0,
            {
              "pose": "low"
            }
          ],
          [
            50,
            {
              "pose": "level"
            }
          ],
          [
            100,
            {
              "pose": "raised"
            }
          ],
          [
            210,
            {
              "pose": "level"
            }
          ]
        ],
        "ashbound_head_crest": [
          [
            0,
            {
              "yaw": 10
            }
          ],
          [
            90,
            {
              "yaw": -6
            }
          ],
          [
            240,
            {
              "yaw": 0
            }
          ]
        ]
      },
      "notes": "Ascending diagonal light strike. Visual aim-line crossing is contactMs; followThroughMs is later motion extremum; gameplay damage remains t=0ms.",
      "contactMs": 24,
      "followThroughMs": 67
    },
    {
      "anim": "blade_light2",
      "durationMs": 240,
      "loop": false,
      "events": [
        {
          "t": 0,
          "type": "hit"
        }
      ],
      "tracks": {
        "ashbound_torso": [
          [
            0,
            {
              "yaw": 12
            }
          ],
          [
            67,
            {
              "yaw": -16,
              "ease": "out"
            }
          ],
          [
            155,
            {
              "yaw": -8
            }
          ],
          [
            240,
            {
              "yaw": 0
            }
          ]
        ],
        "ashbound_arm_right": [
          [
            0,
            {
              "yaw": 72
            }
          ],
          [
            67,
            {
              "yaw": -48,
              "ease": "out"
            }
          ],
          [
            155,
            {
              "yaw": -65
            }
          ],
          [
            240,
            {
              "yaw": 12
            }
          ]
        ],
        "ashbound_arm_left": [
          [
            0,
            {
              "yaw": -10
            }
          ],
          [
            67,
            {
              "yaw": 16
            }
          ],
          [
            240,
            {
              "yaw": 0
            }
          ]
        ],
        "ashbound_blade": [
          [
            0,
            {
              "pose": "raised"
            }
          ],
          [
            50,
            {
              "pose": "level"
            }
          ],
          [
            100,
            {
              "pose": "low"
            }
          ],
          [
            210,
            {
              "pose": "level"
            }
          ]
        ],
        "ashbound_head_crest": [
          [
            0,
            {
              "yaw": -8
            }
          ],
          [
            100,
            {
              "yaw": 7
            }
          ],
          [
            240,
            {
              "yaw": 0
            }
          ]
        ]
      },
      "notes": "Cross-body return slash, opposite direction to light1; level-to-low silhouette. Hit remains t0 unless game designer changes timing.",
      "contactMs": 23,
      "followThroughMs": 67
    },
    {
      "anim": "blade_light3",
      "durationMs": 432,
      "loop": false,
      "events": [
        {
          "t": 0,
          "type": "hit"
        }
      ],
      "tracks": {
        "ashbound_legs_hip": [
          [
            0,
            {
              "x": 0
            }
          ],
          [
            85,
            {
              "x": 2,
              "ease": "out"
            }
          ],
          [
            210,
            {
              "x": 1
            }
          ],
          [
            432,
            {
              "x": 0
            }
          ]
        ],
        "ashbound_torso": [
          [
            0,
            {
              "yaw": -22
            }
          ],
          [
            85,
            {
              "yaw": 32,
              "ease": "out"
            }
          ],
          [
            165,
            {
              "yaw": 24
            }
          ],
          [
            432,
            {
              "yaw": 0
            }
          ]
        ],
        "ashbound_arm_right": [
          [
            0,
            {
              "yaw": -112
            }
          ],
          [
            85,
            {
              "yaw": 86,
              "ease": "out"
            }
          ],
          [
            180,
            {
              "yaw": 105
            }
          ],
          [
            432,
            {
              "yaw": 10
            }
          ]
        ],
        "ashbound_arm_left": [
          [
            0,
            {
              "yaw": 24
            }
          ],
          [
            85,
            {
              "yaw": -24
            }
          ],
          [
            432,
            {
              "yaw": 0
            }
          ]
        ],
        "ashbound_blade": [
          [
            0,
            {
              "pose": "raised"
            }
          ],
          [
            68,
            {
              "pose": "level"
            }
          ],
          [
            120,
            {
              "pose": "low"
            }
          ],
          [
            330,
            {
              "pose": "level"
            }
          ]
        ],
        "ashbound_head_crest": [
          [
            0,
            {
              "yaw": 12
            }
          ],
          [
            125,
            {
              "yaw": -8
            }
          ],
          [
            432,
            {
              "yaw": 0
            }
          ]
        ]
      },
      "notes": "Heavy finishing cleave within the light combo; longer 432ms recovery and 2px visual step. Hit event t0 follows existing gameplay contract.",
      "contactMs": 27,
      "followThroughMs": 85
    },
    {
      "anim": "blade_heavy",
      "durationMs": 700,
      "loop": false,
      "events": [
        {
          "t": 400,
          "type": "hit"
        }
      ],
      "tracks": {
        "ashbound_legs_hip": [
          [
            0,
            {
              "x": 0
            }
          ],
          [
            397,
            {
              "x": -1,
              "ease": "inout"
            }
          ],
          [
            464,
            {
              "x": 2,
              "ease": "out"
            }
          ],
          [
            700,
            {
              "x": 0
            }
          ]
        ],
        "ashbound_torso": [
          [
            0,
            {
              "yaw": -10
            }
          ],
          [
            380,
            {
              "yaw": -24,
              "ease": "inout"
            }
          ],
          [
            447,
            {
              "yaw": 36,
              "ease": "out"
            }
          ],
          [
            700,
            {
              "yaw": 0
            }
          ]
        ],
        "ashbound_arm_right": [
          [
            0,
            {
              "yaw": -45
            }
          ],
          [
            380,
            {
              "yaw": -115,
              "ease": "inout"
            }
          ],
          [
            447,
            {
              "yaw": 105,
              "ease": "out"
            }
          ],
          [
            597,
            {
              "yaw": 65
            }
          ],
          [
            700,
            {
              "yaw": 10
            }
          ]
        ],
        "ashbound_arm_left": [
          [
            0,
            {
              "yaw": 24
            }
          ],
          [
            447,
            {
              "yaw": -34,
              "ease": "out"
            }
          ],
          [
            700,
            {
              "yaw": 0
            }
          ]
        ],
        "ashbound_blade": [
          [
            0,
            {
              "pose": "raised"
            }
          ],
          [
            447,
            {
              "pose": "level"
            }
          ],
          [
            514,
            {
              "pose": "low"
            }
          ],
          [
            680,
            {
              "pose": "level"
            }
          ]
        ],
        "ashbound_head_crest": [
          [
            0,
            {
              "yaw": 10
            }
          ],
          [
            447,
            {
              "yaw": -12
            }
          ],
          [
            700,
            {
              "yaw": 0
            }
          ]
        ]
      },
      "notes": "Charged heavy: release motion shifted 47 ms later so blade crosses aim at ≈399–400ms, aligned with unchanged t=400ms damage event. 700ms total; all original yaw values and eases preserved.",
      "contactMs": 400
    },
    {
      "anim": "blade_special",
      "durationMs": 300,
      "loop": false,
      "events": [
        {
          "t": 0,
          "type": "hit"
        }
      ],
      "tracks": {
        "ashbound_legs_hip": [
          [
            0,
            {
              "yaw": 0
            }
          ],
          [
            100,
            {
              "yaw": 120,
              "ease": "linear"
            }
          ],
          [
            200,
            {
              "yaw": 240,
              "ease": "linear"
            }
          ],
          [
            300,
            {
              "yaw": 360,
              "ease": "linear"
            }
          ]
        ],
        "ashbound_torso": [
          [
            0,
            {
              "yaw": 0
            }
          ]
        ],
        "ashbound_arm_right": [
          [
            0,
            {
              "yaw": 70
            }
          ],
          [
            300,
            {
              "yaw": 70
            }
          ]
        ],
        "ashbound_arm_left": [
          [
            0,
            {
              "yaw": -50
            }
          ],
          [
            300,
            {
              "yaw": -50
            }
          ]
        ],
        "ashbound_blade": [
          [
            0,
            {
              "pose": "level"
            }
          ]
        ],
        "ashbound_head_crest": [
          [
            0,
            {
              "yaw": -8
            }
          ],
          [
            300,
            {
              "yaw": 0
            }
          ]
        ]
      },
      "notes": "Spin Slash full clockwise 360° over 300ms; engine handles red special-trail separately, no red baked in weapon. Root rotation additive to player orientation. Special damage begins t0.",
      "contactMs": 0
    },
    {
      "anim": "blade_dash",
      "durationMs": 150,
      "loop": false,
      "events": [],
      "tracks": {
        "ashbound_torso": [
          [
            0,
            {
              "yaw": -8
            }
          ],
          [
            75,
            {
              "yaw": -12
            }
          ],
          [
            150,
            {
              "yaw": 0
            }
          ]
        ],
        "ashbound_arm_right": [
          [
            0,
            {
              "yaw": -22
            }
          ],
          [
            75,
            {
              "yaw": -40
            }
          ],
          [
            150,
            {
              "yaw": 10
            }
          ]
        ],
        "ashbound_arm_left": [
          [
            0,
            {
              "yaw": 35
            }
          ],
          [
            75,
            {
              "yaw": 42
            }
          ],
          [
            150,
            {
              "yaw": 0
            }
          ]
        ],
        "ashbound_blade": [
          [
            0,
            {
              "pose": "low"
            }
          ],
          [
            150,
            {
              "pose": "level"
            }
          ]
        ],
        "ashbound_head_crest": [
          [
            0,
            {
              "yaw": 3
            }
          ],
          [
            150,
            {
              "yaw": 0
            }
          ]
        ]
      },
      "notes": "Optional dash visual pose only; dash displacement, immunity and afterimages remain engine-controlled."
    }
  ],
  "notes": "Art-only keyframe proposals. Claude owns integration, event dispatch, blending, and performance. All frames drawn from per-part horizontal slice stacks; no full-body flipbook and no engine/gameplay code here."
}
</script>
<script>
'use strict';
// ===== CONFIG: frequently tuned values (Phase 1) =====
// Two canvases: #c = world (GWxGH, set by quality mode), #u = UI/HUD/text, fixed 320x180 layout space overlaid on top.
// World view is resolution independent: cam.z = view zoom x RES (RES = GW/320), so every mode shows the same world area.
const CFG={
res:{w:320,h:180,    // UI layout space (all HUD/menu coordinates). World canvas size comes from the quality mode
 modes:[[320,180,'RETRO'],[480,270,'BALANCED'],[640,360,'SHARP']],def:1}, // saved as S.q; URL ?res=320|480|640 overrides
tile:16,             // world units per floor tile
slice:16,model:16,   // procedural (legacy) models: slice bitmap px / world units one slice covers (density 1.0)
stack:{legacyOver:.4,gapEps:.01},
render:{cacheStatic:1,cacheRotated:1,eliteBuffer:1,preciseCull:1,cropSlices:1}, // cacheRotated: also share buffers while the camera rotates (models with >=3 visible instances) // Phase 1B optimisations (set 0 to compare against the direct Phase 1 path)
//  cacheStatic: walls/pillars/braziers/doors/props are rendered once per camera state into a shared buffer and blitted per instance
//  eliteBuffer: elite outline mode. 0 = direct (stack drawn 4 more times in tint), 1 = small buffer (browser rasterises it on the CPU),
//   2 = large buffer (>=256 px, kept GPU-backed by the browser). 1 and 2 stamp the stack's silhouette at 4 offsets. Dev: F5 cycles modes
//  cropSlices (Phase 2b): authored slices are drawn as their opaque bounding box only plus a transparent border (1 texel, or 2 when a texel is smaller than a screen pixel) so the rotated quad's
//   anti-aliased edge still falls on transparent texels, as with the full image (pixel-identical; skips the transparent
//   part of each rotated quad, ~86% of the hero's fill). Empty slices are skipped.
//  preciseCull: cull from each model's real footprint radius + height instead of fixed screen margins // legacy slice overdraw in src px (Phase 0 look); authored assets draw 1:1. gapEps: tolerance before an extra gap-fill repeat
save:'styxdepths',   // localStorage key - never change (existing saves)
pl:{hp:100,hpVit:10,hpGift:30,speed:95,heavySlow:.35,radius:4,lunge:4,combo:.7,heavyWind:.4,inv:.5,
 dashN:2,dashSpeed:420,dashTime:.15,dashRecharge:1,upSpeed:300,upTime:.2,special:6,spin:.3},
diff:{hpPerCh:.12,dmgPerCh:.04,elite:1.6,maxEnemies:8},
eco:{fountainCost:50,fountainHeal:.3,lavaDmg:6,lavaTick:.4},
fx:{maxParticles:150},
cam:{follow:8,zoom:10,rot:[10,3,4],shakeDecay:10,closeShake:1.6},
dev:{keys:['F3','Backquote']},
// Phase 2 authored hero (Stygian Blade). Angles in degrees. holdWin: ms window in which a landed hit snaps the clip to its contact pose
hero:{on:1,headClamp:45,legsClamp:45,mantleLag:.5,holdWin:50,ghostCache:1}
},P=CFG.pl,E=CFG.eco,C=CFG.cam;
const cv=document.getElementById('c'),uc=document.getElementById('u'),SW=CFG.res.w,SH=CFG.res.h,CX=SW/2,T=CFG.tile,PI=Math.PI,{cos,sin,atan2,min,max,abs}=Math,hyp=Math.hypot;
const X=cv.getContext('2d'),U=uc.getContext('2d'),
// styx-v2 (Art Asset Spec v1.1 §1): ids 01-23 = Art Bible v1.0 slots, 24 = engine-only hit white
ST=['','#0C0A13','#171322','#282336','#40364D','#5B5265','#837B79','#C6B8A4','#F1DFC1','#69503C','#A77A4F','#DBAB65','#4A172B','#882C40','#DB4350','#F18A45','#F3C36D','#153949','#207D86','#62D7D3','#B0F4E7','#344C38','#7C9C50','#9260B1','#FFFFFF'],
// Phase 0 colour index -> styx-v2 id (spec §1.2). PAL = UI/effects, PALM = procedural models (bone 07, flame 16, rot 22)
PAL=[0,1,2,4,23,13,14,8,6,15,11,19,21,19,18,5].map(i=>ST[i]),PALM=[0,1,2,4,23,13,14,7,6,15,16,22,21,19,18,5].map(i=>ST[i]),
DIM='rgba(12,10,19,',cc=c=>typeof c=='string'?c:PAL[c],
rnd=n=>Math.random()*n,ri=n=>rnd(n)|0,cl=(v,a,b)=>v<a?a:v>b?b:v,
adf=(a,b)=>{let d=(a-b)%(2*PI);return d>PI?d-2*PI:d<-PI?d+2*PI:d};
let GW=480,GH=270,RES=1.5,QI=1; // world canvas size + world px per UI px; set by setRes()
// ---- seeded RNG: layouts/spawns/boon offers come from the run seed; combat & cosmetics stay on Math.random
const RNG=s=>()=>{s=s+0x6D2B79F5|0;let t=Math.imul(s^s>>>15,1|s);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296},
mix=(a,b)=>{let h=Math.imul(a^Math.imul(b+1,0x9E3779B1),0x85EBCA6B);h^=h>>>13;h=Math.imul(h,0xC2B2AE35);return(h^h>>>16)>>>0},
sid=s=>s.toString(36).toUpperCase().padStart(7,'0'),
HQ=new URLSearchParams((location.search+'&'+location.hash).replace(/[?#]/g,'&')),
FSEED=HQ.has('seed')?(v=>isNaN(v)?null:v>>>0)(parseInt(HQ.get('seed'),36)):null,
rrn=n=>rr()*n,rri=n=>rrn(n)|0;
let HERO=CFG.hero.on,rr=Math.random,DEV=HQ.has('dev')?1:0,DC=0,RIGT=HQ.has('rigtest')?1:0; // RIGT: Phase 1 articulated rig test (dev only)
// ---- pixel font: 3x5 glyphs, one octal digit per row
const FC="ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789.,!?:+-%/'",
FD='25755 65656 34443 65556 74647 74644 34553 55755 72227 11152 55655 44447 57755 65555 25552 65644 25563 65655 34216 72222 55557 55552 55577 55255 55222 71247 75557 26227 61247 61216 55711 74616 34757 71222 75757 75716 00002 00024 22202 61202 02020 02720 00700 51245 11244 22000'.split(' ');
// all text goes to the UI canvas (320x180 layout space); c = Phase 0 colour index or a hex string
function txt(s,x,y,c=7,k=1,ce){s=(''+s).toUpperCase();if(ce)x-=s.length*2*k;x|=0;y|=0;U.fillStyle=cc(c);
for(const ch of s){const g=FD[FC.indexOf(ch)];if(g)for(let r=0;r<5;r++)for(let b=0;b<3;b++)if(g[r]&(4>>b))U.fillRect(x+b*k,y+r*k,k,k);x+=4*k}}
const wrap=(s,n)=>{const o=[''];for(const w of s.split(' ')){const l=o.length-1;if(o[l]&&(o[l]+' '+w).length>n)o.push(w);else o[l]+=(o[l]?' ':'')+w}return o};
// ---- sprite stacks: parts [z0,z1,type(0 rect,1 ellipse,2 sphere),cx,cy,rx,ry,color,taper]
// part coords are authored on a 16px grid; SF rescales them when CFG.slice changes.
// MD[name] = stack model {sl:[normal,flash,tint] slice arrays (bottom->top), fr: same per animation frame, w,h px, d density
//  (px per world unit AND slices per world unit), px,py pivot offset in px from the image's top-left edge, ov overdraw px, z0 first global tier}
// Procedural models: density 1.0, pivot at the image centre edge, engine height shading. Authored assets: see ASSETS below.
const MD={},SL=CFG.slice,SF=SL/16,SC=(SL-1)/2,MW=CFG.model,MH=MW/2,mkc=(w=SL,h=w)=>{const c=document.createElement('canvas');c.width=w;c.height=h;return c},
shadeSl=(c,z,n)=>{const g=c.getContext('2d');g.globalCompositeOperation='source-atop';g.fillStyle='rgba(0,0,0,'+.45*(1-z/(n-1||1))+')';g.fillRect(0,0,c.width,c.height)},
// flash (hit white, id 24) and tint (telegraph / elite: molten amber, id 15) variants come from the silhouette
vari=(c,col)=>{const d=mkc(c.width,c.height),h=d.getContext('2d');h.drawImage(c,0,0);h.globalCompositeOperation='source-in';h.fillStyle=col;h.fillRect(0,0,d.width,d.height);return d},
model=(nm,fr,o)=>{const M_=Object.assign({fr,sl:fr[0],w:SL,h:SL,d:SL/MW,px:MH*SL/MW,py:MH*SL/MW,ov:CFG.stack.legacyOver*SL/MW,z0:0},o);
 // rw: max distance from pivot to an image corner, hw: top height (world units) - used for culling and buffer sizing
 M_.rw=hyp(max(M_.px,M_.w+M_.ov-M_.px),max(M_.py,M_.h+M_.ov-M_.py))/M_.d;M_.hw=(M_.z0+fr[0][0].length)/M_.d;return MD[nm]=M_};
function mk(nm,n,ps){const sl=[[],[],[]];for(let z=0;z<n;z++){const c=mkc(),g=c.getContext('2d');
for(const[z0,z1,ty,cx,cy,rx,ry,co,tp=1]of ps)if(z>=z0&&z<z1){const f=(z-z0)/(z1-z0),k=(ty==2?Math.sqrt(1-(2*f-1+1/(z1-z0))**2):1+(tp-1)*f)*SF;g.fillStyle=PALM[co];
for(let y=0;y<SL;y++)for(let x=0;x<SL;x++){const u=(x-SC-cx*SF)/(rx*k),v=(y-SC-cy*SF)/(ry*k);if(ty?u*u+v*v<=1:u*u<=1&&v*v<=1)g.fillRect(x,y,1,1)}}
shadeSl(c,z,n);sl[0].push(c);sl[1].push(vari(c,ST[24]));sl[2].push(vari(c,ST[15]))}model(nm,[sl])}
const body=[[0,3,0,0,-2,1.5,1.5,2],[0,3,0,0,2,1.5,1.5,2],[3,8,1,0,0,2.5,4,5],[6,8,0,0,0,1.5,5,7],[8,11,1,0,0,2.5,2.5,7],[10,12,1,-.5,0,2.5,2.5,1],[11,12,1,0,0,1.5,1.5,9]];
mk('p0',12,[...body,[5,6,0,5,4,3.5,.5,13]]);
mk('p1',12,[...body,[5,6,0,3,4,7,.5,7],[5,6,0,7,4,1,1,13]]);
mk('p2',12,[...body,[5,7,0,3,-4,1.5,1.5,9],[5,7,0,3,4,1.5,1.5,9]]);
mk('shade',10,[[0,7,1,0,0,4.5,4.5,3,.5],[6,10,1,0,0,2.8,2.8,4],[7,9,0,2.5,0,.5,1.5,13]]);
mk('archer',10,[[0,3,0,0,-1.5,1,1,8],[0,3,0,0,1.5,1,1,8],[3,7,1,0,0,1.5,3,7],[7,10,1,.5,0,2.5,2.5,7],[8,9,0,2.5,0,.5,1.5,1],[3,8,0,4,0,.5,4.5,9]]);
mk('charger',9,[[0,2,0,-3,-3,1,1,1],[0,2,0,-3,3,1,1,1],[0,2,0,3,-3,1,1,1],[0,2,0,3,3,1,1,1],[2,7,1,-1,0,6,4.5,5],[3,8,1,4.5,0,3,3,7],[6,9,0,5,-4,2,.5,7],[6,9,0,5,4,2,.5,7],[5,6,0,7,0,.5,1.5,6]]);
mk('bloater',10,[[0,9,2,0,0,6,6,11],[3,6,0,5,0,1,1,12],[4,7,0,-3,4,1,1,12],[4,7,0,-2,-4,1,1,12],[8,10,1,0,0,1.5,1.5,9]]);
mk('wisp',6,[[0,6,2,0,0,3.5,3.5,13],[4,6,1,0,0,1.5,1.5,7]]);
mk('hydra',14,[[0,9,1,-2,0,3,3,8],[8,13,1,1,0,6,4.5,7],[8,11,0,5,0,2.5,2.5,7],[11,13,0,4,-2.5,1,1,6],[11,13,0,4,2.5,1,1,6],[13,14,0,-1,0,4,.5,5]]);
mk('warden',15,[[0,9,1,0,0,6.5,6.5,2,.7],[7,11,0,0,0,3,7,15],[9,11,1,0,0,4,4,3],[11,14,1,0,0,3,3,7],[12,13,0,2.5,0,.5,2,6],[14,15,1,0,0,2.5,2.5,9],[5,7,0,5,6,3,1,6],[5,6,0,3,6,5,.5,8]]);
mk('wall',8,[[0,8,0,0,0,8,8,15],[7,8,0,0,0,7,7,3]]);
mk('pillar',13,[[0,2,0,0,0,6,6,15],[2,11,1,0,0,4.5,4.5,8],[11,13,0,0,0,6,6,7]]);
mk('brazier',9,[[0,4,1,0,0,2,2,15],[4,6,1,0,0,5,5,15],[6,8,1,0,0,4,4,9],[8,9,1,0,0,2.5,2.5,10]]);
mk('door',9,[[0,9,0,0,0,8,8,5],[0,9,0,0,-4,8,1,1],[0,9,0,0,4,8,1,1],[8,9,0,0,0,7,7,6]]);
mk('npc',13,[[0,9,1,0,0,4.5,4.5,1,.6],[9,12,1,0,0,2.5,2.5,7],[10,13,1,-1,0,3,3,4],[12,13,1,1,0,1,1,10]]);
mk('mirror',12,[[0,12,0,0,0,1,5,13],[0,12,0,0,-5.5,1.5,1,10],[0,12,0,0,5.5,1.5,1,10],[11,12,0,0,0,1.5,6,10],[0,1,0,0,0,3,6,15]]);
mk('rack',9,[[0,5,0,0,0,2,7,15],[2,9,0,0,-4,.5,.5,13],[2,9,0,0,0,.5,.5,7],[2,8,0,0,4,1,1,9]]);
mk('fountain',8,[[0,3,1,0,0,7,7,8],[3,4,1,0,0,6,6,14],[0,7,1,0,0,1.5,1.5,7],[7,8,1,0,0,3,3,13]]);
mk('spear',1,[[0,1,0,0,0,8,.5,7]]);
// ---- authored assets (Art Asset Spec v1.1 §2-3, Format A): manifest + base64 indexed PNG, embedded so the game stays one offline file.
// Atlas: slices left->right (slice 0 = bottom), frames top->bottom. pivot = CENTRE of pixel [px,py] (Phase 1A lock). tiers = global [first,last].
// density = px per world unit = slices per world unit. engineShade false = no automatic height darkening (art is painted in palette).
const SRCJ=f=>JSON.parse(document.getElementById(f).textContent),ASSETS=[
{m:SRCJ('stx_ashbound_legs_hip_base.manifest.json'),
 png:'iVBORw0KGgoAAAANSUhEUgAAANgAAAAYCAMAAACvFsNrAAAASFBMVEUAAAAMChMXEyIoIzZANk1bUmWDe3nGuKTx38FpUDynek/bq2VKFyuILEDbQ1DxikXzw20VOUkgfYZi19Ow9Oc0TDh8nFCSYLF81hItAAAAAXRSTlMAQObYZgAAATtJREFUeNrtltGuwyAIhmthFyh9/9cdYHuSIWbd0iX2xP8SLfKJQJdlampq6h8Jd13o7EP7cpHdLTDDQwTYIW69cPciEFRIrSs9AjF7+4PEXBpfFhE1bhbQgyO77i/5xQ8KmEXjQ8VkaoE51Sh7XAKGTUAxGBhYDsAAYjDd3gXLp8D4eKP+gI3Z1qifMTybMaBo+3cZI3dBHTBOcMiDbZuCUaJuwX5o/1mNSezknxwnATAsd0Ms9npxdI+26CtJAdZ1Bcqvj/oPLOdbTgGuAAJWWjBLZCl0h4RhF6zJGKOB5aA9jTTHJMpojknrY7Cn6IpJW6J8gRQU2UhzbG+K57uidsTa02noOfYezLX1fQExaPcjzTF+N6DBOzr20+kOO9Qc08zYP1UTP2t1hRd3izlWu8RVf/1TU1Pf6wlNFBHakesZiQAAAABJRU5ErkJggg=='},
{m:SRCJ('stx_ashbound_torso_base.manifest.json'),
 png:'iVBORw0KGgoAAAANSUhEUgAAAHgAAAAYCAMAAAAGTsm6AAAASFBMVEUAAAAMChMXEyIoIzZANk1bUmWDe3nGuKTx38FpUDynek/bq2VKFyuILEDbQ1DxikXzw20VOUkgfYZi19Ow9Oc0TDh8nFCSYLF81hItAAAAAXRSTlMAQObYZgAAAStJREFUeNrtlcGOwzAIRCMxHKD2pf3/f12MXakBIqVSc1lljkPiBwSTbbv1HyUXH69iyraMwJXYx5BK4lpAVX+AHnUBGbwkCaxaJGSC66zvACFCcf6ICEo/l9x7JyLOhEHlBPB6xcCESGBXasayU8UTbOSQau8GJuYMMAL5K/s0ZaUUu7QCsQC8wQQJ/gCbT3t/FOslWK6fvp/himB/ProfYFUUYAvsknXPXOECPFvxwhZe8MAx+PEFWPiVwZPwDODZIC7A9H3F4odlsLebz1Xc3uCT3xjOHQEuEvJIBM9xjNPV2hzqONWY4LgrhimUp3rDwhI4XBv4xBfXtTUU99i3R7Gi1kemHJh+JnjvygXVygAONhrmMkL5N9DfbOVaayMcrfGL/4G3bh3qD/2TDtyoNrHPAAAAAElFTkSuQmCC'},
{m:SRCJ('stx_ashbound_head_crest_base.manifest.json'),
 png:'iVBORw0KGgoAAAANSUhEUgAAAEAAAAAQCAMAAACROYkbAAAASFBMVEUAAAAMChMXEyIoIzZANk1bUmWDe3nGuKTx38FpUDynek/bq2VKFyuILEDbQ1DxikXzw20VOUkgfYZi19Ow9Oc0TDh8nFCSYLF81hItAAAAAXRSTlMAQObYZgAAAKlJREFUeNrdU1EOxSAIMwoiht3/uq+aTJEly/te/xAolWpKnwURvcRmRu8NVAEf917rqrALCANqVUehyiwitGORHV8TZr6/AJiy6iGIpInXU8Gwb2Cmqo4g51KY74nEgyDnu4N4Agf7xsxdIsGasAhaIGgHAf+vYCS9guEC9hIJ1g7oQjlW0skr6Cs/XThtAB8253yGArclOsNnf0rDhWhLyKfjJX3o0/wASZIGrjT+pzUAAAAASUVORK5CYII='},
{m:SRCJ('stx_ashbound_arm_left_base.manifest.json'),
 png:'iVBORw0KGgoAAAANSUhEUgAAADAAAAAQCAMAAABncAyDAAAASFBMVEUAAAAMChMXEyIoIzZANk1bUmWDe3nGuKTx38FpUDynek/bq2VKFyuILEDbQ1DxikXzw20VOUkgfYZi19Ow9Oc0TDh8nFCSYLF81hItAAAAAXRSTlMAQObYZgAAAFpJREFUeNrtkbEOwCAIRB08zBHv/3+3NtEGO5B269C3PcMFgVJ+HlIH0fugZvWSzCw4hfHg3MpIhgAAsm2O5RN4uwXc8gBw/Xl2WK6ucywymzrbAp2vt/jlIx9UGgMqnAM/xAAAAABJRU5ErkJggg=='},
{m:SRCJ('stx_ashbound_arm_right_socket_manifest_proposed_v02.json'),
 png:'iVBORw0KGgoAAAANSUhEUgAAADAAAAAQCAMAAABncAyDAAAASFBMVEUAAAAMChMXEyIoIzZANk1bUmWDe3nGuKTx38FpUDynek/bq2VKFyuILEDbQ1DxikXzw20VOUkgfYZi19Ow9Oc0TDh8nFCSYLF81hItAAAAAXRSTlMAQObYZgAAAGdJREFUeNrtj10OwCAIg01QSXHe/7pDNoc/yQ6wrG+t/QRC+HUpq14LUTXaZPJIisSpT0T6J+DeiHIHEUAahzZA3yHMDmgmnB2wwgbkBeBnZQO4j6B6aAb0Re2CFvRCXa4Mm6+z/5hOXiwDHqCRAhUAAAAASUVORK5CYII='},
{m:SRCJ('stx_ashbound_mantle_base_manifest.json'),
 png:'iVBORw0KGgoAAAANSUhEUgAAAPAAAAAYCAMAAADznIBPAAAASFBMVEUAAAAMChMXEyIoIzZANk1bUmWDe3nGuKTx38FpUDynek/bq2VKFyuILEDbQ1DxikXzw20VOUkgfYZi19Ow9Oc0TDh8nFCSYLF81hItAAAAAXRSTlMAQObYZgAAAG5JREFUeNrtlLENACEMAym+QvH+6zKBC0vxA8JXWijhiMgYIYQQQgghPAig5bwQKYOevvQ+7gZiDpgfwi82Z49wkfpivk1Y/DI/TLi8uX/ZXCJMzkPMed/Clhxfafn1wk2TPE9Y3pVNYvYtHcK7LO0kCRCtoii0AAAAAElFTkSuQmCC'},
{m:SRCJ('stx_ashbound_blade_level_32x8_s3.manifest.json'),
 png:'iVBORw0KGgoAAAANSUhEUgAAAGAAAAAICAMAAAAx4Qo9AAAASFBMVEUAAAAMChMXEyIoIzZANk1bUmWDe3nGuKTx38FpUDynek/bq2VKFyuILEDbQ1DxikXzw20VOUkgfYZi19Ow9Oc0TDh8nFCSYLF81hItAAAAAXRSTlMAQObYZgAAAFxJREFUeNrlkMEKwDAIQz1Uh+n//++qpatO2GWnsWC18GIKJfqDlAivMyDH1JqbdTuFS/LU/UiHgDbEvFpjuQyq0K6Zz7Y96IUH6iEe69SK4+P2Rbhxuz/tJ/ptnSSABGzs55UVAAAAAElFTkSuQmCC'},
{m:SRCJ('stx_ashbound_blade_raised_32x8_s3.manifest.json'),
 png:'iVBORw0KGgoAAAANSUhEUgAAAGAAAAAICAMAAAAx4Qo9AAAASFBMVEUAAAAMChMXEyIoIzZANk1bUmWDe3nGuKTx38FpUDynek/bq2VKFyuILEDbQ1DxikXzw20VOUkgfYZi19Ow9Oc0TDh8nFCSYLF81hItAAAAAXRSTlMAQObYZgAAAF5JREFUeNrlkkEOwCAIBDkIZpf//7cVaWItt95aEvEw4xKNIn8oiPB1Bq1HFczHuni3UsPG574IZDtLtdlzBEA4ks+mu0a/8WyLBWgY1e04nojBZ3qh5fnkmf+RH3IA944Dn6DN7MwAAAAASUVORK5CYII='},
{m:SRCJ('stx_ashbound_blade_low_32x8_s3.manifest.json'),
 png:'iVBORw0KGgoAAAANSUhEUgAAAGAAAAAICAMAAAAx4Qo9AAAASFBMVEUAAAAMChMXEyIoIzZANk1bUmWDe3nGuKTx38FpUDynek/bq2VKFyuILEDbQ1DxikXzw20VOUkgfYZi19Ow9Oc0TDh8nFCSYLF81hItAAAAAXRSTlMAQObYZgAAAFdJREFUeNrlkkEKwDAIBD1Uy67//29rY8AEPPXWLiQeJqMgEflDIMLXPWjnSK2DeZyNt343gDzuqK6XPe8BwrHwJMX35NaMAMJNe3aacqyIlWvn6xd/yAUqXQOf2TSV9AAAAABJRU5ErkJggg=='}],
AST={ok:0,n:0,err:[]};
// opaque bounding box of a slice grown by P texels: [x,y,w,h], or 0 if the slice is fully transparent
function opaqueBox(c,P){const d=c.getContext('2d').getImageData(0,0,c.width,c.height).data,w=c.width;let x0=w,y0=c.height,x1=-1,y1=-1;
 for(let i=3,p=0;i<d.length;i+=4,p++)if(d[i]){const x=p%w,y=p/w|0;if(x<x0)x0=x;if(x>x1)x1=x;if(y<y0)y0=y;if(y>y1)y1=y}
 if(x1<0)return 0;x0=max(0,x0-P);y0=max(0,y0-P);x1=min(w-1,x1+P);y1=min(c.height-1,y1+P);return[x0,y0,x1-x0+1,y1-y0+1]}
// pre-cropped copy of a slice (its padded opaque box) drawn whole in place of the full slice: same pixels, a fraction of the fill
function cropSl(c,b1,b2){c.bb=b1;c.b2=b2;if(!b1)return;const mk_=bb=>{const k=mkc(bb[2],bb[3]);k.getContext('2d').drawImage(c,bb[0],bb[1],bb[2],bb[3],0,0,bb[2],bb[3]);return k};c.cc=mk_(b1);c.c2=mk_(b2)}
function fromAtlas(im,m){const[w,h]=m.slice,n=m.slices,F=m.frames||1,t=m.tiers||[0,n-1];
if(im.width!=w*n||im.height!=h*F)throw Error(m.id+': atlas '+im.width+'x'+im.height+', expected '+w*n+'x'+h*F);
if(t[1]-t[0]+1!=n)throw Error(m.id+': tiers do not match slice count');
const fr=[];for(let f=0;f<F;f++){const sl=[[],[],[]];for(let i=0;i<n;i++){const c=mkc(w,h);c.getContext('2d').drawImage(im,i*w,f*h,w,h,0,0,w,h);
if(m.engineShade)shadeSl(c,i,n);const fl=vari(c,ST[24]),tn=vari(c,ST[15]),b1=opaqueBox(c,1),b2=opaqueBox(c,2);for(const v of[c,fl,tn])cropSl(v,b1,b2);sl[0].push(c);sl[1].push(fl);sl[2].push(tn)}fr.push(sl)}
model(m.variant&&m.variant!='base'?m.id+'_'+m.variant:m.id,fr,{w,h,d:m.density||1,px:m.pivot[0]+.5,py:m.pivot[1]+.5,ov:0,z0:t[0],man:m})}
// decode every embedded PNG once before the title screen; a failed asset is logged and the procedural model stays in use
function loadAssets(){return Promise.all(ASSETS.map(a=>new Promise(res=>{const im=new Image();
im.onload=()=>{try{fromAtlas(im,a.m);AST.n++}catch(e){AST.err.push(e.message);console.warn(e)}res()};
im.onerror=()=>{AST.err.push(a.m.id+': PNG decode failed');console.warn(AST.err.at(-1));res()};im.src='data:image/png;base64,'+a.png}))).then(()=>{const A=MD.ashbound_arm_left;
 if(A)for(const[nm,a0,a1]of[['lo',0,2],['hi',2,3]])model('ashbound_arm_left_'+nm,A.fr.map(f=>f.map(v=>v.slice(a0,a1))),{w:A.w,h:A.h,d:A.d,px:A.px,py:A.py,ov:0,z0:A.z0+a0,man:A.man});HREADY=heroCheck();AST.ok=1})}
// animation clips: stx_ashbound_blade_animations_v02.json (approved pack v0.2, SHA-256 6323b39c...), embedded byte-for-byte above
const HERO_ANIM=SRCJ('stx_ashbound_blade_animations_v02.json');
// ---- Phase 2: authored Ashbound hero for the Stygian Blade (approved pack v0.2; spec v1.1 §2; Phase 1D/1E/2 validation rules)
// Parts are drawn by rig() (Phase 1B): tier-by-tier, then by part order o. Angles are radians relative to the actor yaw (= aim, p.a),
// offsets are world units in the actor frame. Clip times are ms on the game clock tm, so clips freeze with gameplay during hit-stop.
// Visual only: nothing here reads input, changes gameplay state or calls Math.random.
// heroCheck: the authored protagonist is enabled only if every required component decoded and matches its manifest/clip contract;
// otherwise the procedural hero stays in use and the reasons are listed in the F3 HUD (HREADY = list of problems, [] = ready)
let HREADY=['ASSETS LOADING'];
function heroCheck(){const P=[],eq=(a,b)=>JSON.stringify(a)==JSON.stringify(b),
 need={ashbound_legs_hip:[0,9],ashbound_torso:[9,5],ashbound_head_crest:[14,4],ashbound_arm_left:[10,3],ashbound_arm_right:[10,3],ashbound_mantle:[4,10],
  ashbound_blade_level:[10,3],ashbound_blade_raised:[10,3],ashbound_blade_low:[10,3],ashbound_arm_left_lo:[10,2],ashbound_arm_left_hi:[12,1]};
 for(const k in need){const m=MD[k];if(!m){P.push('MISSING '+k);continue}
  if(m.z0!=need[k][0]||m.sl[0].length!=need[k][1]||m.d!=1.5||m.sl[1].length!=need[k][1])P.push('BAD STACK '+k);
  if(m.man&&!/_(lo|hi)$/.test(k)&&(m.man.tiers[0]!=m.z0||m.man.tiers[1]-m.man.tiers[0]+1!=m.sl[0].length))P.push('TIERS '+k)}
 const ar=MD.ashbound_arm_right;if(ar&&!eq(ar.man.sockets&&ar.man.sockets.palm,[12,8,11]))P.push('ARM_RIGHT PALM SOCKET');
 for(const v of['level','raised','low']){const b=MD['ashbound_blade_'+v];if(b&&(b.man.parent!='ashbound_arm_right'||!eq(b.man.anchor,[8,0])||!eq(b.man.pivot,[4,4])||!eq(b.man.parentSocketLocal,[12,8,11])))P.push('BLADE '+v+' ATTACHMENT')}
 const ids=new Set((HERO_ANIM.animations||[]).map(c=>c.anim));
 for(const a of['blade_idle','blade_move','blade_light1','blade_light2','blade_light3','blade_heavy','blade_special','blade_dash'])if(!ids.has(a))P.push('MISSING CLIP '+a);
 for(const c of HERO_ANIM.animations||[]){if(!(c.durationMs>0)||!c.tracks||!Object.keys(c.tracks).length)P.push('BAD CLIP '+c.anim);
  for(const pn in c.tracks){if(!/^ashbound_(legs_hip|torso|head_crest|arm_left|arm_right|blade)$/.test(pn))P.push('UNKNOWN TRACK '+pn);
   for(const[,k]of c.tracks[pn])if(k.pose&&!MD['ashbound_blade_'+k.pose])P.push('MISSING POSE '+k.pose)}
  if(c.events.length&&c.contactMs==null)P.push('NO CONTACTMS '+c.anim)}
 return P}
const HC={},HTR={},EZ={out:u=>1-(1-u)*(1-u),in:u=>u*u,inout:u=>u*u*(3-2*u),linear:u=>u},D2R=PI/180,U15=1/1.5,
rotv=(x,y,a)=>[x*cos(a)-y*sin(a),x*sin(a)+y*cos(a)];
for(const c of HERO_ANIM.animations){HC[c.anim]=c;const tr=HTR[c.anim]={};                       // per-clip, per-part, per-channel key lists
 for(const pn in c.tracks){tr[pn]={};for(const[t,k]of c.tracks[pn])for(const ch in k)if(ch!='ease')(tr[pn][ch]=tr[pn][ch]||[]).push([t,k[ch],EZ[k.ease]||EZ.linear])}}
// sample a channel at t ms: numeric channels interpolate between the keys that carry them (ease on the arriving key); pose holds (step)
function hsmp(an,pn,ch,t,d=0){const k=HTR[an][pn]&&HTR[an][pn][ch];if(!k)return d;if(ch=='pose'){let v=k[0][1];for(const q of k)if(q[0]<=t)v=q[1];return v}
 if(t<=k[0][0])return k[0][1];for(let i=1;i<k.length;i++)if(t<=k[i][0]){const a=k[i-1],b=k[i];return a[1]+(b[1]-a[1])*b[2]((t-a[0])/(b[0]-a[0]||1))}return k.at(-1)[1]}
// clip state. One-shot clips (attacks, dash) play to the end, then the idle/move loop resumes. ov: dev/bench override {an,t}
const HA={an:'blade_idle',t0:0,held:0,ly:0,lt:0,ov:null},HP={spin:0,lift:0,an:'',t:0,pose:''},
heroReady=()=>!HREADY.length,heroOn=()=>HERO&&!S.cw&&heroReady(),
heroPlay=an=>{HA.an=an;HA.t0=tm;HA.held=0};
function heroClip(){if(HA.ov)return[HA.ov.an,HA.ov.t];
 // contact hold (presentation only): a landed hit starts hit-stop (hs); show the clip's contact pose (contactMs = blade crossing the aim)
 // for the freeze instead of whatever frame it was on, then continue from contact. Damage timing is untouched.
 let c=HC[HA.an],t=(tm-HA.t0)*1e3;if(hs>0&&!HA.held&&c.contactMs!=null&&c.events.length&&abs(t-c.contactMs)<=CFG.hero.holdWin){HA.t0=tm-c.contactMs/1e3;HA.held=1;t=c.contactMs}
 if(!c.loop&&t<c.durationMs)return[HA.an,t];
 const lp=(p.ix||p.iy)?'blade_move':'blade_idle';if(HA.an!=lp){HA.an=lp;HA.t0=tm;t=0}return[lp,t%HC[lp].durationMs]}
// parts for clip an at t ms; L = legs yaw relative to the aim. Rig rules: head clamp, mantle lag, left-arm z12 before torso, blade on the palm.
function heroPose(an,t,L){const s=(pn,ch,d)=>hsmp(an,pn,ch,t,d),H=CFG.hero,lx=s('ashbound_legs_hip','x',0),
 Tr=s('ashbound_torso','yaw',0)*D2R,Hd=Tr+cl(s("ashbound_head_crest","yaw",0)*D2R,-H.headClamp*D2R,H.headClamp*D2R),Mn=L+H.mantleLag*(Tr-L),
 aR=Tr+s('ashbound_arm_right','yaw',0)*D2R,aL=Tr+s('ashbound_arm_left','yaw',0)*D2R,[rx,ry]=rotv(lx*U15,0,L),
 [arx,ary]=rotv(0,6*U15,Tr),[alx,aly]=rotv(0,-6*U15,Tr),[bx,by]=rotv(8*U15,0,aR),pose=s('ashbound_blade','pose','level');
 HP.spin=s('ashbound_legs_hip','yaw',0)*D2R;HP.lift=s('ashbound_legs_hip','z',0)*U15;HP.an=an;HP.t=t;HP.pose=pose;
 return[{m:'ashbound_mantle',a:Mn,o:0},{m:'ashbound_legs_hip',a:L,o:1},{m:'ashbound_torso',a:Tr,o:1},{m:'ashbound_head_crest',a:Hd,o:1},
  {m:'ashbound_arm_left_lo',a:aL,ox:alx,oy:aly,o:2},{m:'ashbound_arm_left_hi',a:aL,ox:alx,oy:aly,o:.5},
  {m:'ashbound_arm_right',a:aR,ox:arx,oy:ary,o:3},{m:'ashbound_blade_'+pose,a:aR,ox:arx+bx,oy:ary+by,o:4}].map(q=>(q.ox=(q.ox||0)+rx,q.oy=(q.oy||0)+ry,q))}
// in-game hero: legs face movement (flipped when backpedalling), ease to the aim when idle, and stay within +-45 deg of the aim
function heroParts(){const[an,t]=heroClip(),dt=min(.1,max(0,tm-HA.lt));HA.lt=tm;
 HA.ly+=adf((p.ix||p.iy)?p.ly:p.a,HA.ly)*min(1,dt*10);let d=adf(HA.ly,p.a);if(abs(d)>PI/2)d=adf(d+PI,0);
 return HP.last=heroPose(an,t,cl(d,-CFG.hero.legsClamp*D2R,CFG.hero.legsClamp*D2R))}
// dash afterimage = authored rig silhouette (flash white). Each ghost is rendered once into its own small buffer and blitted at its alpha;
// it re-renders only if the camera rotation/zoom changed (Chase/Close turn), so a dash costs ~1 draw per ghost instead of a full stack.
// tolerance: a 0.25 s fading ghost is not re-rendered for camera turns < ~3 deg or zoom/spacing changes < 3% (Chase follows the aim)
function stkGhost(f,sx,sy,a,sc,lf,al){const m=f.g;
 if(!CFG.hero.ghostCache){stk(m,sx,sy,a,1,sc,lf,al);return}
 if(!f.c||f.gw!=GW||abs(adf(cam.r,f.r))>.05||abs(cam.z/f.z-1)>.03||abs(cam.sp/f.sp-1)>.03){const c=f.c||(f.c=mkc(8,8)),b=prep(c,m,sc,lf);D=b.g;rig(m,b.R,b.A,a,1,sc,lf,1);D=X;
  f.gw=GW;f.r=cam.r;f.z=cam.z;f.sp=cam.sp;f.R=b.R;f.A=b.A;f.w=b.bw;f.h=b.bh}
 X.setTransform(1,0,0,1,0,0);X.globalAlpha=al;X.drawImage(f.c,0,0,f.w,f.h,Math.round(sx)-f.R,Math.round(sy)-f.A,f.w,f.h);X.globalAlpha=1;DC++}

// legacy hero upper body (tiers 6-11 of p0/p1/p2) as separate parts: used only by the Phase 1 rig test (#rigtest / F4)
for(let i=0;i<3;i++)model('pu'+i,MD['p'+i].fr.map(f=>f.map(v=>v.slice(6))),{z0:6});
// ---- data tables
// views: name, zoom, slice spacing, camera screen-y anchor (fraction of screen height). Zoom is multiplied by RES per quality mode
const VW=[['OVERVIEW',1,1,.5],['CHASE',1.6,1.3,125/180],['CLOSE',2.5,1.6,112/180]],
// name,light dmg,reach,arc,light cooldown,heavy dmg,unlock cost,special
WP=[['STYGIAN BLADE',20,30,1.1,.24,48,0,'SPIN SLASH'],['ETERNAL SPEAR',27,48,.45,.38,62,40,'RETURNING THROW'],['TWIN FISTS',11,22,1,.12,34,60,'RISING UPPERCUT']],
// model,hp,speed,radius,obols,knockback,lift,scale
EN=[['shade',40,48,5,5,1,0,1],['archer',30,38,5,6,1,0,1],['charger',75,30,7,8,.5,0,1],['bloater',45,55,6,6,1,0,1],['wisp',24,42,4,7,1,9,1],['hydra',150,0,9,0,0,0,1.5],['warden',600,42,10,0,.15,0,1.7]],
// chambers: t banner, pool = enemy types 0..pool-1, el elites, boon offered on clear, f fountain chance, boss type + bar name. Last row = final chamber
CH=[{t:'THE DESCENT BEGINS. THE DEAD STIR.',pool:2},
{t:'COLD HANDS REACH FROM THE DARK.',pool:3},
{t:'BONES RATTLE IN THE EMBERLIGHT.',pool:5,f:1},
{t:'AN ELITE GUARD BARS THE WAY.',pool:5,el:1,boon:1},
{t:'THE RIVER OF FIRE RUNS CLOSE.',pool:5,f:.5},
{t:'WHISPERS PROMISE NO ESCAPE.',pool:5,f:1},
{t:'THREE SKULLS RISE: THE BONE HYDRA.',boss:5,boon:1,n:'BONE HYDRA'},
{t:'THE LAST GUARD OF THE DEPTHS.',pool:5,el:1,boon:1},
{t:'THE WARDEN OF THE DEAD AWAITS.',boss:6,n:'WARDEN OF THE DEAD'}],
// boss arena setup by enemy type
BS={5:()=>{for(let i=0;i<3;i++)spawn(5,(6.5+i*3)*T,3.5*T).cd=1+i*.8},6:()=>spawn(6,W*8,4*T)},
BN=[['ARES FURY','+25% LIGHT DAMAGE'],['HERMES STEP','+20% MOVE SPEED'],['ZEUS TRAIL','DASH LEAVES A DAMAGING TRAIL'],['POSEIDON WAVE','HEAVY ATTACKS FIRE A SHOCKWAVE'],['DEMETER GIFT','+30 MAX HP AND FULL HEAL'],['DIONYSUS SIP','LIFESTEAL 3%'],['ATHENA MIND','SPECIAL COOLDOWN -30%'],['ARTEMIS EYE','15% CRIT FOR 2X DAMAGE'],['CHAOS MARK','+15% ALL DAMAGE']],
MU=[['VITALITY','+10 MAX HP',5,10],['MIGHT','+5% DAMAGE',5,15],['REFLEX','+1 DASH CHARGE',1,60],['FAVOR','START WITH A RANDOM BOON',1,80],['DEATH DEFIANCE','REVIVE ONCE AT 30% HP',1,100]],
QT=['THE NIGHT WATCHES OVER YOU, CHILD.','EVEN SHADES TIRE. YOU MUST NOT.','THE WARDEN FEARS WHAT HE CANNOT HOLD.','DARKNESS IS A GIFT. SPEND IT WELL.','THE HYDRA HAS THREE HEADS. MIND THEM ALL.','DEATH IS BUT A DOOR HOME.'],
PN=['','MIRROR OF NIGHT','FOUNTAIN: HEAL 30% FOR 50 OBOLS','WEAPON RACK'];
// ---- state + save (same key and fields as before; ls = last run seed, added in Phase 0; q = quality mode, added in Phase 1)
let S={dk:0,u:[0,0,0,0,0],w:[1,0,0],cw:0,best:0,runs:0,ls:'',q:CFG.res.def};
function load(){try{const d=JSON.parse(localStorage.getItem(CFG.save)||'{}');if(d&&typeof d=='object')Object.assign(S,d)}catch(e){}
const u=Array.isArray(S.u)?S.u:[],w=Array.isArray(S.w)?S.w:[];S.u=MU.map((m,i)=>cl(u[i]|0,0,m[2]));S.w=WP.map((_,i)=>i&&!w[i]?0:1);
S.cw=S.w[S.cw]?S.cw:0;S.dk=+S.dk||0;S.best=+S.best||0;S.runs=+S.runs||0;S.q=CFG.res.modes[S.q]?S.q|0:CFG.res.def}
load();
const save=()=>{try{localStorage.setItem(CFG.save,JSON.stringify(S))}catch(e){}};
let st=0,menu=0,paused=0,R=null,W=1,H=1,g=[],en=[],pr=[],pt=[],tx=[],fx=[],af=[],props=[],cleared=0,ban='',banT=0,hs=0,shake=0,tm=0,now=0,endT=0,boonT=0,near=0,bmx=0,view=0;
const fc=document.createElement('canvas'),K={},M={x:CX,y:60,l:0,r:0},
p={x:0,y:0,a:0,hp:100,inv:0,dash:0,dx:0,dy:0,dc:2,dr:0,ac:0,cb:0,ct:0,hv:0,sc:0,spin:0,up:0,lt:0,fl:0,ai:0,ix:0,iy:0,ly:0},
cam={x:0,y:0,r:0,z:1,sp:1,oy:VW[0][3]*GH,c:1,s:0,ox:GW/2,py:VW[0][3]*GH},
bn=i=>R?R.b[i]:0,mhp=()=>P.hp+P.hpVit*S.u[0]+P.hpGift*bn(4),mdc=()=>P.dashN+S.u[2],shk=v=>shake=max(shake,v),
ws=(x,y)=>{x-=cam.x;y-=cam.y;return[cam.ox+cam.z*(cam.c*x-cam.s*y),cam.py+cam.z*(cam.s*x+cam.c*y)]},
sw=(x,y)=>{x=(x-cam.ox)/cam.z;y=(y-cam.py)/cam.z;return[cam.x+cam.c*x+cam.s*y,cam.y-cam.s*x+cam.c*y]},
wtf=()=>X.setTransform(cam.z*cam.c,cam.z*cam.s,-cam.z*cam.s,cam.z*cam.c,cam.ox-cam.z*(cam.c*cam.x-cam.s*cam.y),cam.py-cam.z*(cam.s*cam.x+cam.c*cam.y)),
rst=()=>X.setTransform(1,0,0,1,0,0),
sol=(x,y)=>{if(x<0||y<0||x>=W*T||y>=H*T)return 1;const t=g[(x>>4)+(y>>4)*W];return t==1||t==2||t==3||t==5},
fr=(x,y,r)=>!(sol(x-r,y-r)||sol(x+r,y-r)||sol(x-r,y+r)||sol(x+r,y+r));
function mv(e,dx,dy,r){let h=0;if(fr(e.x+dx,e.y,r))e.x+=dx;else h=1;if(fr(e.x,e.y+dy,r))e.y+=dy;else h=1;return h}
function burst(x,y,n,c,sp){while(n--){const a=rnd(7),v=rnd(sp);pt.push({x,y,z:4,vx:cos(a)*v,vy:sin(a)*v,vz:20+rnd(70),t:.3+rnd(.4),c})}if(pt.length>CFG.fx.maxParticles)pt.splice(0,pt.length-CFG.fx.maxParticles)}
const shoot=(x,y,a,sp,r,d,f,t=4,k=0)=>pr.push({x,y,vx:cos(a)*sp,vy:sin(a)*sp,r,d,f,t,k}),
tel=(x,y,r,line,t,a,w)=>fx.push({k:line?2:1,x,y,r,t,a,w}),
slash=(x,y,a,r,w,c)=>fx.push({k:0,x,y,a,r,w,t:.15,c}),
say=(x,y,s,c,t=.8)=>tx.push({x,y,s,c,t});
// ---- rooms (layout randomness uses rr = seeded room RNG)
function room(w,h){W=w;H=h;g=new Uint8Array(w*h);for(let i=0;i<w*h;i++){const x=i%w,y=i/w|0;g[i]=x==0||y==0||x==w-1||y==h-1?1:0}
g[w>>1]=5;en=[];pr=[];pt=[];tx=[];fx=[];af=[];props=[];cleared=0;boonT=0;bmx=0;near=0;cam.x=p.x=(w>>1)*T+8;cam.y=p.y=(h-2)*T+8}
// floor: the recipe (colours + seeded fleck positions, same RNG calls as Phase 0) is kept so the bitmap can be
// re-rendered at RES px per world unit whenever the quality mode changes, without touching the seeded RNG
let FL=null;
function paint(a,b){const f=[];for(let i=0;i<W*H;i++){const x=i%W*T,y=(i/W|0)*T;f.push(x+2+rri(12),y+2+rri(12))}FL={a,b,f};drawFloor()}
function drawFloor(){if(!FL)return;const k=RES,q=max(1,k|0),t=T*k;fc.width=W*t;fc.height=H*t;const f=fc.getContext('2d');
for(let i=0;i<W*H;i++){const x=i%W*t,y=(i/W|0)*t;f.fillStyle=(i%W+(i/W|0))%2?FL.a:FL.b;f.fillRect(x,y,t,t);
f.fillStyle=ST[1];f.fillRect(x,y,t,q);f.fillRect(x,y,q,t);f.fillStyle=ST[4];f.fillRect(FL.f[2*i]*k|0,FL.f[2*i+1]*k|0,2*k|0,q)}}
function ft(far){for(let k=0;k<300;k++){const x=1+rri(W-2),y=1+rri(H-2);if(!g[x+y*W]&&hyp(x*T+8-p.x,y*T+8-p.y)>far)return[x*T+8,y*T+8]}return[W*8,H*8]}
function spawn(t,x,y,el){const d=EN[t],h=d[1]*(1+CFG.diff.hpPerCh*(R.ch-1))*(el?CFG.diff.elite:1),e={t,x,y,bx:x,hp:h,mh:h,r:d[3],a:PI/2,s:0,tm:0,cd:1+rnd(1.5),kx:0,ky:0,fl:0,el,sh:0,ph:rnd(6)};en.push(e);return e}
function chamber(n){R.ch=n;rr=RNG(mix(R.seed,n));const c=CH[n-1],boss=c.boss!=null,el=c.el,mid=()=>W>>1;room(boss?19:15+rri(5),boss?13:10+rri(4));
if(!boss){for(let k=3+rri(4);k--;){const x=2+rri(W-4),y=2+rri(H-4);if(abs(x-mid())>1)g[x+y*W]=2+rri(2)}
for(let k=1+rri(2);k--;){const x=2+rri(W-5),y=2+rri(H-6);for(let j=0;j<2;j++)if(!g[x+j+y*W]&&abs(x+j-mid())>0)g[x+j+y*W]=4}}
if(boss)BS[c.boss]();
else for(let k=min(CFG.diff.maxEnemies,3+(n*.6|0));k--;){const[x,y]=ft(80);spawn(rri(c.pool),x,y,el)}
if(c.f&&(c.f>=1||rr()<c.f)){const[x,y]=ft(50);props.push({x,y,m:'fountain',k:2,a:0})}
bmx=en.reduce((a,e)=>a+(e.t>4?e.mh:0),0);paint(ST[3],ST[2]);ban=c.t;banT=3.5}
function hub(){st=1;menu=0;R=null;rr=Math.random;room(13,10);g[W>>1]=6;cleared=1;
props=[{x:3*T,y:3*T+8,m:'npc',k:0,a:.6},{x:2*T,y:6*T,m:'mirror',k:1,a:0},{x:11*T,y:5*T+8,m:'rack',k:3,a:PI}];
HA.an='blade_idle';HA.ov=null;paint(ST[4],ST[3]);Object.assign(p,{hp:mhp(),inv:0,dash:0,hv:0,sc:0,spin:0,up:0,dc:mdc()});ban='THE HOUSE OF THE DEAD';banT=3}
function start(){const seed=FSEED!=null?FSEED:Math.random()*4294967296>>>0,sr=RNG(mix(seed,0));
R={ch:0,ob:0,dk:0,k:0,t:0,b:BN.map(_=>0),dd:0,seed};S.runs++;S.ls=sid(seed);save();st=2;if(S.u[3])R.b[sr()*BN.length|0]++;p.hp=mhp();p.dc=mdc();p.sc=0;chamber(1)}
// ---- combat
function hit(e,d,kb,a,li){if(e.dead)return;d*=(1+.05*S.u[1])*(1+.15*bn(8))*(li?1+.25*bn(0):1);const cr=rnd(1)<.15*bn(7);if(cr)d*=2;d=Math.round(d);
e.hp-=d;e.fl=.12;const k=EN[e.t][5];e.kx+=cos(a)*kb*k;e.ky+=sin(a)*kb*k;say(e.x,e.y,d+(cr?'!':''),cr?ST[16]:7,.7);burst(e.x,e.y,4,6,60);
if(bn(5))p.hp=min(mhp(),p.hp+d*.03*bn(5));hs=max(hs,.04);if(e.hp<=0)kill(e)}
function kill(e){e.dead=1;burst(e.x,e.y,14,e.t>4?7:4,110);shk(e.t>4?8:3);if(!R)return;R.k++;const o=EN[e.t][4]+ri(4),d=e.t==5?15:e.t==6?100:e.el?4:0;R.ob+=o;
if(d){R.dk+=d;S.dk+=d;say(e.x,e.y-8,'+'+d+' DARKNESS',4,1.2)}else say(e.x,e.y-8,'+'+o,ST[16])}
function hurt(d,nf){if(st!=2||p.hp<=0)return;if(!nf){if(p.inv>0||p.dash>0||p.up>0)return;p.inv=P.inv;hs=max(hs,.06);shk(5)}
d=Math.round(d*(1+CFG.diff.dmgPerCh*(R.ch-1)));p.hp-=d;p.fl=.15;say(p.x,p.y,'-'+d,6,.7);burst(p.x,p.y,5,5,70);
if(p.hp<=0){if(S.u[4]&&!R.dd){R.dd=1;p.hp=mhp()*.3;p.inv=1.5;ban='DEATH DEFIED';banT=2;burst(p.x,p.y,25,13,120)}
else{p.hp=0;st=3;endT=now;S.best=max(S.best,R.ch);save()}}}
function swing(r,arc,d,kb,h,li){slash(p.x,p.y,p.a,r,arc,li?7:9);let n=0;for(const e of en){const dx=e.x-p.x,dy=e.y-p.y;
if(hyp(dx,dy)<r+e.r&&(arc>3||abs(adf(atan2(dy,dx),p.a))<arc)){hit(e,d,kb,atan2(dy,dx),li);n++}}if(n){hs=max(hs,h);shk(kb/40)}}
function boom(e){e.dead=1;burst(e.x,e.y,20,9,140);shk(7);slash(e.x,e.y,0,44,9,9);if(hyp(p.x-e.x,p.y-e.y)<48)hurt(25);
for(const o of en)if(o!=e&&hyp(o.x-e.x,o.y-e.y)<46+o.r)hit(o,40,150,atan2(o.y-e.y,o.x-e.x))}
function special(){if(p.sc>0||p.dash>0)return;p.sc=P.special*Math.pow(.7,bn(6));const w=S.cw;
if(!w){p.spin=P.spin;if(heroOn())heroPlay('blade_special');swing(WP[0][2]*1.5,9,42,180,.07)}else if(w==1)shoot(p.x,p.y,p.a,330,8,32,1,1.2,2);else{p.up=P.upTime;p.hv=0}}
function dash(){if(p.dc>0&&p.dash<=0&&p.up<=0){p.dc--;p.dash=P.dashTime;if(heroOn())heroPlay('blade_dash');p.ai=0;const m=p.ix||p.iy;p.dx=m?p.ix:cos(p.a);p.dy=m?p.iy:sin(p.a);p.hv=0;burst(p.x,p.y,5,13,50)}}
function use(){const o=near;if(!o)return;if(o.k==1)mirror();else if(o.k==3)rack();
else if(o.k==2&&R.ob>=E.fountainCost&&p.hp<mhp()){R.ob-=E.fountainCost;p.hp=min(mhp(),p.hp+mhp()*E.fountainHeal);burst(p.x,p.y,15,13,90);say(p.x,p.y,'HEALED',11,1)}}
// ---- enemy AI: (e,dt,dist,angle,speed)
const go=(e,a,sp,dt)=>{e.a=a;return mv(e,cos(a)*sp*dt,sin(a)*sp*dt,e.r)},
AI=[(e,dt,d,an,sp)=>{if(e.s){if(e.tm<=0){e.s=0;e.cd=.9;slash(e.x,e.y,e.a,26,1.2,6);if(d<30)hurt(10)}}else if(d<22&&e.cd<=0){e.s=1;e.tm=.4;tel(e.x,e.y,28,0,.4)}else go(e,an,sp,dt)},
(e,dt,d,an,sp)=>{if(d<70)go(e,an+PI,sp,dt);else if(d>130)go(e,an,sp,dt);else go(e,an+(e.ph>3?1.57:-1.57),sp*.5,dt);e.a=an;if(e.cd<=0&&d<200){e.cd=2+rnd(1);shoot(e.x,e.y,an,95,3,10)}},
(e,dt,d,an,sp)=>{if(e.s==1){if(e.tm<=0){e.s=2;e.tm=.9}}
else if(e.s==2){if(go(e,e.ca,250,dt)){e.s=3;e.tm=1.5;shk(4);burst(e.x,e.y,8,7,80);say(e.x,e.y,'STUNNED',13,1)}else{if(d<e.r+6)hurt(18);if(e.tm<=0){e.s=0;e.cd=2}}}
else if(e.s==3){e.a+=dt*8;if(e.tm<=0){e.s=0;e.cd=1}}
else if(e.cd<=0&&d<170){e.s=1;e.tm=.6;e.ca=e.a=an;tel(e.x,e.y,160,1,.6,an,e.r)}else go(e,an,sp,dt)},
(e,dt,d,an,sp)=>{if(e.s){if(e.tm<=0)boom(e)}else if(d<30){e.s=1;e.tm=1;tel(e.x,e.y,46,0,1)}else go(e,an,sp,dt)},
(e,dt,d,an,sp)=>{e.a=an;const a=an+(d<70?PI:0)+sin(tm*2+e.ph)*1.3;e.x=cl(e.x+cos(a)*sp*dt,24,W*T-24);e.y=cl(e.y+sin(a)*sp*dt,24,H*T-24);
if(e.s){if(e.tm<=0){shoot(e.x,e.y,an,110,2,7);e.tm=.18;if(--e.s<1)e.cd=3}}else if(e.cd<=0&&d<190){e.s=3;e.tm=.3}},
(e,dt,d,an)=>{e.a=an;e.x=e.bx+sin(tm*1.5+e.ph)*5;if(e.s){if(e.tm<=0){e.s=0;e.cd=1.2+en.length*.6;for(let i=-2;i<3;i++)shoot(e.x,e.y,an+i*.22,85,3,11)}}
else if(e.cd<=0){e.s=1;e.tm=.5;tel(e.x,e.y,14,0,.5)}},
(e,dt,d,an,sp)=>{const p2=e.hp<e.mh/2;if(p2&&!e.p2){e.p2=1;e.st=0;ban='THE WARDEN CALLS THE DEAD';banT=2.5;shk(8)}
if(e.p2&&(e.st-=dt)<=0&&en.length<4){e.st=11;for(let i=0;i<2+!e.q;i++){const[x,y]=ft(60);spawn(i%2?4:0,x,y);burst(x,y,8,4,60)}e.q=1}
if(e.s==1){if(e.tm<=0){e.s=0;e.cd=p2?.8:1.2;slash(e.x,e.y,e.ca,60,1.4,6);shk(5);if(d<62&&abs(adf(an,e.ca))<1.4)hurt(22)}}
else if(e.s==2){if(e.tm<=0){e.s=3;e.tm=.55}}
else if(e.s==3){if(go(e,e.ca,300,dt)||e.tm<=0){e.s=0;e.cd=1.3}else if(d<e.r+8)hurt(24)}
else if(e.s==4){if(e.tm<=0){e.s=0;e.cd=1.2;for(let i=0;i<16;i++)shoot(e.x,e.y,i*PI/8+e.ph,75,3,12)}}
else if(e.cd<=0){e.ca=e.a=an;e.tm=.5;if(p2&&rnd(1)<.3){e.s=4;tel(e.x,e.y,34,0,.5)}else if(d<64){e.s=1;tel(e.x,e.y,62,0,.5,an,1.4)}else{e.s=2;tel(e.x,e.y,180,1,.5,an,e.r+2)}}
else go(e,an,p2?56:sp,dt)}];
// ---- update
function update(dt){tm+=dt;if(st==2)R.t+=dt;const[wx,wy]=sw(M.x*RES,M.y*RES);p.a=atan2(wy-p.y,wx-p.x);
let ix=(K.KeyD|0)-(K.KeyA|0),iy=(K.KeyS|0)-(K.KeyW|0),l=hyp(ix,iy);if(l){ix/=l;iy/=l;const x=cam.c*ix+cam.s*iy;iy=-cam.s*ix+cam.c*iy;ix=x}p.ix=ix;p.iy=iy;if(l)p.ly+=adf(atan2(iy,ix),p.ly)*min(1,dt*12); // ly: lower-body facing (rig test only)
p.ac-=dt;p.ct-=dt;p.sc-=dt;p.inv-=dt;p.fl-=dt;p.spin-=dt;const w=WP[S.cw],pr4=P.radius,ghost=()=>{if((p.ai-=dt)<=0){p.ai=.03;af.push({x:p.x,y:p.y,a:p.a,t:.25,g:heroOn()?HP.last||heroParts():0,s:HP.spin});return 1}};
if(p.dash>0){p.dash-=dt;mv(p,p.dx*P.dashSpeed*dt,p.dy*P.dashSpeed*dt,pr4);if(ghost()&&bn(2))for(const e of en)if(e.sh<=0&&hyp(e.x-p.x,e.y-p.y)<16+e.r){e.sh=.2;hit(e,12*bn(2),40,p.a)}}
else if(p.up>0){p.up-=dt;mv(p,cos(p.a)*P.upSpeed*dt,sin(p.a)*P.upSpeed*dt,pr4);ghost();for(const e of en)if(e.sh<=0&&hyp(e.x-p.x,e.y-p.y)<14+e.r){e.sh=.4;hit(e,38,170,p.a);shk(4)}}
else{const sp=P.speed*(1+.2*bn(1))*(p.hv>0?P.heavySlow:1);mv(p,ix*sp*dt,iy*sp*dt,pr4);
if(p.hv>0){if((p.hv-=dt)<=0){swing(w[2]*1.35,1.7,w[5],220,.07);if(bn(3))shoot(p.x,p.y,p.a,210,10,26*bn(3),1,.5,1);p.ac=.3;shk(3)}}
else if(p.ac<=0){if(M.l){if(p.ct<=0)p.cb=0;const f=p.cb==2;if(heroOn())heroPlay(['blade_light1','blade_light2','blade_light3'][p.cb]);swing(w[2],w[3],w[1]*(f?1.6:1),f?140:60,.045,1);p.cb=(p.cb+1)%3;p.ct=P.combo;p.ac=w[4]*(f?1.8:1);mv(p,cos(p.a)*P.lunge,sin(p.a)*P.lunge,pr4)}
else if(M.r){p.hv=P.heavyWind;if(heroOn())heroPlay('blade_heavy')}}}
if(p.dc<mdc()&&(p.dr+=dt)>=P.dashRecharge){p.dr=0;p.dc++}
if(g[(p.x>>4)+(p.y>>4)*W]==4&&p.dash<=0&&p.up<=0){if((p.lt-=dt)<=0){p.lt=E.lavaTick;hurt(E.lavaDmg,1)}}else p.lt=.15;
for(const e of en){if(e.dead)continue;const dx=p.x-e.x,dy=p.y-e.y;e.fl-=dt;e.sh-=dt;e.cd-=dt;e.tm-=dt;
if(abs(e.kx)+abs(e.ky)>1){mv(e,e.kx*dt,e.ky*dt,e.r);e.kx*=1-8*dt;e.ky*=1-8*dt}
AI[e.t](e,dt,hyp(dx,dy),atan2(dy,dx),EN[e.t][2])}
for(let i=0;i<en.length;i++)for(let j=i+1;j<en.length;j++){const a=en[i],b=en[j],dx=b.x-a.x,dy=b.y-a.y,d=hyp(dx,dy)||1,o=(a.r+b.r-d)/2;
if(o>0&&a.t<5&&b.t<5){mv(a,-dx/d*o,-dy/d*o,a.r);mv(b,dx/d*o,dy/d*o,b.r)}}
for(const o of pr){o.t-=dt;if(o.k==2&&o.t<.85){const a=atan2(p.y-o.y,p.x-o.x);o.vx=cos(a)*380;o.vy=sin(a)*380;if(hyp(p.x-o.x,p.y-o.y)<10)o.t=0}
o.x+=o.vx*dt;o.y+=o.vy*dt;if(sol(o.x,o.y)){if(o.k==2)o.t=min(o.t,.85);else o.t=0}
if(o.f){for(const e of en)if(e.sh<=0&&hyp(e.x-o.x,e.y-o.y)<o.r+e.r){e.sh=.3;hit(e,o.d,80,atan2(o.vy,o.vx))}}
else if(p.dash<=0&&hyp(p.x-o.x,p.y-o.y)<o.r+4){hurt(o.d);o.t=0}}
en=en.filter(e=>!e.dead);pr=pr.filter(o=>o.t>0);
for(const o of pt){o.t-=dt;o.x+=o.vx*dt;o.y+=o.vy*dt;o.z+=o.vz*dt;o.vz-=250*dt;if(o.z<0){o.z=0;o.vx*=.5;o.vy*=.5}}
for(const a of[tx,fx,af])for(const o of a)o.t-=dt;
const live=o=>o.t>0;pt=pt.filter(live);tx=tx.filter(live);fx=fx.filter(live);af=af.filter(live);banT-=dt;
near=0;for(const o of props){const d=hyp(p.x-o.x,p.y-o.y)||1;if(d<12){p.x+=(p.x-o.x)/d*(12-d);p.y+=(p.y-o.y)/d*(12-d)}if(d<30)near=o}
if(st!=2){if(st==1&&g[(p.x>>4)+(p.y>>4)*W]==6)start();return}
const last=R.ch==CH.length;
if(!cleared&&!en.length){cleared=1;pr=pr.filter(o=>o.f);shk(4);if(last){boonT=1.2;ban='THE WARDEN FALLS';banT=3}
else{g[W>>1]=6;burst((W>>1)*T+8,12,20,13,90);ban='THE WAY OPENS';banT=2;if(CH[R.ch-1].boon)boonT=.8}}
if(boonT>0&&(boonT-=dt)<=0){if(last){st=4;endT=now;S.best=CH.length+1;save()}else boons()}
if(g[(p.x>>4)+(p.y>>4)*W]==6)chamber(R.ch+1)}
function camUp(dt){const v=VW[view],k=min(1,dt*C.zoom),f=min(1,dt*C.follow);cam.x+=(p.x-cam.x)*f;cam.y+=(p.y-cam.y)*f;cam.z+=(v[1]*RES-cam.z)*k;cam.sp+=(v[2]-cam.sp)*k;cam.oy+=(v[3]*GH-cam.oy)*k;
if(!menu&&!paused&&st<3)cam.r+=adf(view?-PI/2-p.a:0,cam.r)*min(1,dt*C.rot[view]);
// settle exactly on targets (avoids float values a few ulps off that put slice edges on pixel ties; also keeps the static cache warm)
if(abs(cam.z-v[1]*RES)<1e-9)cam.z=v[1]*RES;if(abs(cam.sp-v[2])<1e-9)cam.sp=v[2];if(abs(cam.oy-v[3]*GH)<1e-9)cam.oy=v[3]*GH;if(!view&&abs(adf(0,cam.r))<1e-9)cam.r=0;cam.c=cos(cam.r);cam.s=sin(cam.r);
shake*=1-min(1,dt*C.shakeDecay);const q=shake*(view>1?C.closeShake:1)*RES;cam.ox=GW/2+(rnd(2)-1)*q;cam.py=cam.oy+(rnd(2)-1)*q}
// ---- menus
function mirror(s=0){menu={ti:'MIRROR OF NIGHT     DARKNESS '+S.dk,sel:s,esc:1,it:MU.map((m,i)=>{const r=S.u[i],c=m[3]*(r+1);
return[m[0]+' '+r+'/'+m[2],m[1]+(r<m[2]?'   COST '+c:'   MAXED'),()=>{if(r<m[2]&&S.dk>=c){S.dk-=c;S.u[i]++;save();p.hp=mhp();p.dc=mdc()}mirror(i)}]})}}
function rack(s=0){menu={ti:'WEAPON RACK     DARKNESS '+S.dk,sel:s,esc:1,it:WP.map((w,i)=>[w[0]+(S.cw==i?' (EQUIPPED)':''),(S.w[i]?'EQUIP':'UNLOCK FOR '+w[6]+' DARKNESS')+'   Q: '+w[7],
()=>{if(S.w[i])S.cw=i;else if(S.dk>=w[6]){S.dk-=w[6];S.w[i]=1;S.cw=i}save();rack(i)}])}}
function boons(){const br=RNG(mix(R.seed,100+R.ch)),a=BN.map((_,i)=>i).sort(()=>br()-.5).slice(0,3);M.l=M.r=0;
menu={ti:'THE GODS OFFER A BOON',sel:1,cards:1,it:a.map(i=>[BN[i][0],BN[i][1],()=>{R.b[i]++;if(i==4)p.hp=mhp();menu=0}])}}
const mr=i=>menu.cards?[22+i*94,48,88,84]:[50,36+i*25,220,21],inr=i=>{const[x,y,w,h]=mr(i);return M.x>=x&&M.x<x+w&&M.y>=y&&M.y<y+h};
function dim(a){U.fillStyle=DIM+a+')';U.fillRect(0,0,SW,SH)}
function drawMenu(){dim(.82);txt(menu.ti,CX,20,10,1,1);menu.it.forEach((it,i)=>{const[x,y,w,h]=mr(i),s=i==menu.sel;U.fillStyle=PAL[s?10:4];U.fillRect(x-1,y-1,w+2,h+2);U.fillStyle=PAL[s?3:2];U.fillRect(x,y,w,h);
if(menu.cards){wrap(it[0],20).forEach((l,j)=>txt(l,x+w/2,y+10+j*7,10,1,1));wrap(it[1],20).forEach((l,j)=>txt(l,x+w/2,y+38+j*7,7,1,1))}else{txt(it[0],x+5,y+4,10);txt(it[1],x+5,y+12,7)}});
txt(menu.esc?'W/S MOVE   E OR CLICK SELECT   ESC CLOSE':'A/D MOVE   E OR CLICK SELECT',CX,SH-12,8,1,1)}
// ---- render
// ---- stack renderer (spec v1.1 §3). A model's slices are w x h px at density d: each slice spans w/d world units and slice i is raised
// (z0+i)/d world units x view spacing. Where one slice step is taller than 1 screen px the slice is repeated to fill the gap.
// Authored assets draw 1:1 (no overdraw) around their centre-of-pixel pivot; nothing is smoothed.
function stk(m,sx,sy,a,v=0,sc=1,lf=0,al=1){if(Array.isArray(m))return rig(m,sx,sy,a,v,sc,lf,al);
const M_=MD[m],sl=M_.sl[v],z=cam.z*sc,k=z/M_.d,s=cam.sp*k,n=max(1,Math.ceil(s-CFG.stack.gapEps)),C=cos(a+cam.r)*k,Q=sin(a+cam.r)*k,b=sy-lf*cam.sp*z,w=M_.w+M_.ov,h=M_.h+M_.ov;
D.globalAlpha=al;const cr=CFG.render.cropSlices&&!M_.ov,p2=k<1;for(let i=0;i<sl.length;i++){const im=sl[i],bb=cr&&(p2?im.b2:im.bb);if(cr&&!bb)continue;DC+=n;
 for(let j=0;j<n;j++){D.setTransform(C,Q,-Q,C,sx,b-(M_.z0+i+j/n)*s);if(bb)D.drawImage(p2?im.c2:im.cc,bb[0]-M_.px,bb[1]-M_.py);else D.drawImage(im,-M_.px,-M_.py,w,h)}}D.globalAlpha=1}
// articulated actor (Phase 2 groundwork). parts = [{m:model, a:yaw relative to the actor, ox,oy:anchor offset in world units in the
// actor's frame, o:order within one height}]. Slices of all parts are drawn in world-height order (tier by tier; mixed densities allowed),
// then by part order, so overlapping parts interleave instead of one whole part covering another (spec v1.1 §2.1 depth sort).
function rig(parts,sx,sy,a,v=0,sc=1,lf=0,al=1){const z=cam.z*sc,b=sy-lf*cam.sp*z,q=[],ca=cos(a+cam.r),sa=sin(a+cam.r);
for(const pt_ of parts){const M_=MD[pt_.m];if(!M_)continue;const k=z/M_.d,s=cam.sp*k,n=max(1,Math.ceil(s-CFG.stack.gapEps)),ox=pt_.ox||0,oy=pt_.oy||0,
r=a+(pt_.a||0)+cam.r,C=cos(r)*k,Q=sin(r)*k,x=sx+z*(ca*ox-sa*oy),y=b+z*(sa*ox+ca*oy),sl=M_.sl[v];
for(let i=0;i<sl.length;i++)q.push([(M_.z0+i)/M_.d,pt_.o||0,sl[i],C,Q,x,y-(M_.z0+i)*s,s/n,n,M_])}
q.sort((u,w)=>u[0]-w[0]||u[1]-w[1]);D.globalAlpha=al;
const cr=CFG.render.cropSlices;for(const[,,img,C,Q,x,y,d,n,M_]of q){const p2=C*C+Q*Q<1,bb=cr&&!M_.ov?(p2?img.b2:img.bb):null;if(bb===0)continue;DC+=n;
 for(let j=0;j<n;j++){D.setTransform(C,Q,-Q,C,x,y-j*d);if(bb)D.drawImage(p2?img.c2:img.cc,bb[0]-M_.px,bb[1]-M_.py);else D.drawImage(img,-M_.px,-M_.py,M_.w+M_.ov,M_.h+M_.ov)}}D.globalAlpha=1}
// ---- Phase 1B render optimisations. D = current target context for stk/rig (the world canvas, or an offscreen buffer)
let D=X;const BUF=[mkc(8,8),mkc(8,8)],SPOOL=[],SCACHE=new Map();let SCK='',SPN=0;
// screen-space extent of a model or rig: [radius around the pivot, height above the base] in world-canvas px
function ext(m,sc=1,lf=0){const z=cam.z*sc;let r=0,h=0;if(Array.isArray(m)){for(const q of m){const M_=MD[q.m];if(M_){r=max(r,hyp(q.ox||0,q.oy||0)+M_.rw);h=max(h,M_.hw)}}}
else{r=MD[m].rw;h=MD[m].hw}return[r*z+2,(h+lf)*cam.sp*z]}
const onScr=(m,sx,sy,sc,lf,pad=0)=>{if(!CFG.render.preciseCull)return sx>-30*RES&&sx<GW+30*RES&&sy>-20*RES&&sy<GH+70*RES;
 const[r,h]=ext(m,sc,lf);return sx+r+pad>=0&&sx-r-pad<=GW&&sy+r+pad>=0&&sy-h-r-pad<=GH};
// size + clear a buffer for a stack; returns its anchor (pivot position inside the buffer)
function prep(c,m,sc,lf){const[r,h]=ext(m,sc,lf),R=Math.ceil(r)+1,A=Math.ceil(h+r)+1,bw=2*R,bh=A+R;
 if(c.width<bw||c.height<bh){c.width=max(c.width,bw);c.height=max(c.height,bh)}const g=c.getContext('2d');g.setTransform(1,0,0,1,0,0);g.globalAlpha=1;
 g.globalCompositeOperation='source-over';g.clearRect(0,0,bw,bh);g.imageSmoothingEnabled=false;return{g,R,A,bw,bh}}
// static stacks (no animation, no flash): one render per model+yaw per camera state, shared by every instance.
// Axis-aligned camera (Overview): every tile-grid instance shares one sub-pixel phase, so the buffer is rendered at that phase and blitted at
// whole-pixel offsets -> identical to drawing each stack directly. Rotating camera (Chase/Close): phases differ per instance, so the buffer
// is rendered at phase 0 and blitted at the nearest pixel (<=0.5 px placement difference, same shapes and colours).
function stkStatic(m,sx,sy,a,sc=1,lf=0){const al_=Math.abs(Math.sin(2*cam.r))<2e-4,k=(al_?'q'+Math.round(cam.r/(PI/2)):cam.r)+'|'+cam.z+'|'+cam.sp+'|'+GW;if(k!=SCK){SCACHE.clear();SCK=k;SPN=0}
 const ix=al_?Math.floor(sx+5e-4):Math.round(sx),iy=al_?Math.floor(sy+5e-4):Math.round(sy),fx=(sx-ix<5e-4?0:sx-ix),fy=(sy-iy<5e-4?0:sy-iy),key=m+'|'+a.toFixed(5)+'|'+sc+'|'+lf+(al_?'|'+fx.toFixed(3)+','+fy.toFixed(3):'');let e=SCACHE.get(key);
 if(!e){const c=SPOOL[SPN]||(SPOOL[SPN]=mkc(8,8));SPN++;const b=prep(c,m,sc,lf);D=b.g;stk(m,b.R+(al_?fx:0),b.A+(al_?fy:0),a,0,sc,lf,1);D=X;e={c,R:b.R,A:b.A,w:b.bw,h:b.bh};SCACHE.set(key,e)}
 X.setTransform(1,0,0,1,0,0);X.drawImage(e.c,0,0,e.w,e.h,ix-e.R,iy-e.A,e.w,e.h);DC++}
// elite: stack rendered once (same sub-pixel phase as on screen), outline = its silhouette in tint 15 stamped at 4 offsets, then the stack
const BUFG=[mkc(256,256),mkc(256,256)]; // mode 2: large enough that browsers keep them GPU-accelerated
function stkElite(m,sx,sy,a,v,sc,lf,al,eo){const B_=CFG.render.eliteBuffer==2?BUFG:BUF,ix=Math.floor(sx),iy=Math.floor(sy),b=prep(B_[0],m,sc,lf);D=b.g;stk(m,b.R+sx-ix,b.A+sy-iy,a,v,sc,lf,1);D=X;
 const t=B_[1];if(t.width<b.bw||t.height<b.bh){t.width=max(t.width,b.bw);t.height=max(t.height,b.bh)}const g=t.getContext('2d');g.setTransform(1,0,0,1,0,0);
 g.globalCompositeOperation='copy';g.drawImage(B_[0],0,0,b.bw,b.bh,0,0,b.bw,b.bh);g.globalCompositeOperation='source-in';g.fillStyle=ST[15];g.fillRect(0,0,b.bw,b.bh);g.globalCompositeOperation='source-over';
 const x0=ix-b.R,y0=iy-b.A;X.setTransform(1,0,0,1,0,0);for(const[ox,oy]of[[eo,0],[-eo,0],[0,eo],[0,-eo]])X.drawImage(t,0,0,b.bw,b.bh,x0+ox,y0+oy,b.bw,b.bh);
 X.globalAlpha=al;X.drawImage(B_[0],0,0,b.bw,b.bh,x0,y0,b.bw,b.bh);X.globalAlpha=1;DC+=5}
const STATIC=new Set(['wall','pillar','brazier','door','npc','mirror','rack','fountain']);
// Phase 2 benchmark mode (#bench)
// ---- #bench: built-in benchmark for real hardware (dev only; never touches the save). Fixed scene: chamber 4 layout (fixed seed),
// 14 enemies clustered around the hero (every 4th elite), AI frozen, hero cycling through every Stygian Blade clip incl. dash ghosts.
// Measures 3 resolutions x 3 views, with the authored hero and then the legacy procedural hero (A/B). Results stay on screen.
const BENCH=HQ.has('bench')?{i:-1,ph:0,t:0,bt:0,rows:[],acc:null,done:0,gt:0}:null,
BSEQ=['blade_light1','blade_light2','blade_light3','blade_heavy','blade_special','blade_dash','blade_move','blade_idle'],
BJOBS=[1,0].flatMap(h=>[0,1,2].flatMap(r=>[0,1,2].map(v=>[h,r,v])));
function benchStep(dt){const B=BENCH;if(B.done)return;
 if(B.i<0){if(!AST.ok)return;st=2;menu=0;R={ch:0,ob:0,dk:0,k:0,t:0,b:BN.map(_=>0),dd:0,seed:0x5EED5};chamber(4);en=[];ban='';banT=0;
  for(let k=0;k<14;k++){const a=k/14*PI*2,d=34+(k%3)*14,e=spawn(k%5,p.x+cos(a)*d,p.y-24+sin(a)*d,k%4==3);e.a=a+PI}
  p.a=-PI/2;p.ix=p.iy=0;B.i=0;B.ph=0;B.t=0}
 const J=BJOBS[B.i];
 if(B.ph==0){HERO=J[0];setRes(J[1]);view=J[2];B.ph=1;B.t=0;B.acc={n:0,raw:0,cpu:0,dc:0,dmax:0}}
 B.t+=dt;B.bt+=dt*1e3;
 // hero clip cycle (override clock) + dash ghosts during the dash clip
 let q=B.bt%3300,an='blade_idle';for(const c of BSEQ){const d=HC[c].durationMs+(c=='blade_idle'||c=='blade_move'?500:150);if(q<d){an=c;break}q-=d}
 HA.ov={an,t:min(q,HC[an].durationMs-.01)};
 for(const f of af)f.t-=dt;af=af.filter(f=>f.t>0);
 if(an=='blade_dash'&&(B.gt-=dt)<=0){B.gt=.03;af.push({x:p.x,y:p.y,a:p.a,t:.25,g:HERO&&heroReady()?HP.last||heroParts():0,s:0})}
 if(B.ph==1&&B.t>2){B.ph=2;B.t=0}
 else if(B.ph==2){const A=B.acc;A.n++;A.raw+=MT.raw||0;A.cpu+=MT.last||0;A.dc+=MT.dc;A.dmax=max(A.dmax,MT.dc);
  if(B.t>=3){B.rows.push([J,A.n/B.t,A.raw/A.n,A.cpu/A.n,A.dc/A.n,A.dmax]);B.ph=0;if(++B.i>=BJOBS.length){B.done=1;HERO=CFG.hero.on;HA.ov=null;setRes(S.q);view=1;
   window.BENCH_RESULT=B.rows.map(([j,f,fm,c,d,dm])=>({hero:j[0]?'authored':'legacy',res:CFG.res.modes[j[1]][2],view:VW[j[2]][0],fps:+f.toFixed(1),frameMs:+fm.toFixed(2),cpuMs:+c.toFixed(2),draws:Math.round(d),drawsMax:dm}));
   console.table(window.BENCH_RESULT)}}}}
function benchHud(){const B=BENCH;U.fillStyle=DIM+'.85)';
 if(!B.done){U.fillRect(0,0,SW,9);const J=BJOBS[max(0,B.i)]||[1,0,0];txt('BENCHMARK '+(B.i+1)+'/'+BJOBS.length+'  '+(J[0]?'AUTHORED':'LEGACY')+' HERO  '+CFG.res.modes[J[1]][2]+'  '+VW[J[2]][0]+'  - DO NOT TOUCH',4,2,10);return}
 U.fillRect(6,6,SW-12,SH-12);txt('BENCHMARK RESULTS   FPS / FRAME MS / CPU MS / DRAWS AVG (MAX)',12,10,10);
 B.rows.forEach(([j,f,fm,c,d,dm],i)=>{const y=19+i*8;txt((j[0]?'HERO ':'OLD  ')+CFG.res.modes[j[1]][2].padEnd(9)+VW[j[2]][0].padEnd(9)+(f.toFixed(0)+' FPS').padEnd(9)+fm.toFixed(1).padEnd(6)+c.toFixed(2).padEnd(7)+Math.round(d)+' ('+dm+')',12,y,j[0]?7:8)});
 txt('SCREENSHOT THIS AND SEND IT. OPEN THE GAME NORMALLY TO PLAY.',CX,SH-11,13,1,1)}
function render(){rst();X.fillStyle=PAL[1];X.fillRect(0,0,GW,GH);U.clearRect(0,0,SW,SH);if(!st)title();else scene();if(DEV)devHud();if(BENCH)benchHud()}
function scene(){wtf();X.drawImage(fc,0,0,W*T,H*T);const dl=[],ps=ws(p.x,p.y),tall=13*cam.sp*cam.z,eo=max(1,Math.round(RES)),
add=(m,x,y,a,v,sc,lf,al,el)=>{const[sx,sy]=ws(x,y);if(onScr(m,sx,sy,sc,lf,el?eo:0))dl.push([sy,m,sx,a,v,sc,lf,al,el])};
for(let i=0;i<W*H;i++){const t=g[i],x=i%W*T,y=(i/W|0)*T;
if(t==4){X.fillStyle=PAL[(tm*3+i)%2<1?9:6];X.fillRect(x+1,y+1,14,14);X.fillStyle=ST[16];X.fillRect(x+5+sin(tm*2+i)*3,y+6,3,2)}
else if(t==6){X.fillStyle=PAL[13];X.globalAlpha=.55+.4*sin(tm*6);X.fillRect(x,y,T,T);X.globalAlpha=1}
else if(t){const[sx,sy]=ws(x+8,y+8),mn=['','wall','pillar','brazier','','door'][t];if(onScr(mn,sx,sy,1,0))dl.push([sy,mn,sx,0,0,1,0,sy>ps[1]+2&&sy<ps[1]+tall&&abs(sx-ps[0])<12*cam.z?.35:1])}}
for(const f of fx)if(f.k){X.fillStyle=PAL[6];X.globalAlpha=.25+.3*(f.t*10%1);if(f.k>1){X.save();X.translate(f.x,f.y);X.rotate(f.a);X.fillRect(0,-f.w,f.r,f.w*2);X.restore()}
else{X.beginPath();X.moveTo(f.x,f.y);f.w<3?X.arc(f.x,f.y,f.r,f.a-f.w,f.a+f.w):X.arc(f.x,f.y,f.r,0,7);X.fill()}}
X.globalAlpha=1;X.fillStyle='rgba(0,0,0,.45)';for(const e of[p,...en]){X.beginPath();X.arc(e.x,e.y,(e.r||4)*(e.t>4?1.5:1),0,7);X.fill()}
for(const f of af)if(f.g){const[sx,sy]=ws(f.x,f.y);if(onScr(f.g,sx,sy,1,0))dl.push([sy,f.g,sx,f.a+f.s,1,1,0,f.t*1.8,0,f])}else add('p'+S.cw,f.x,f.y,f.a,1,1,p.up>0?4:0,f.t*1.8);
for(const o of props)add(o.m,o.x,o.y,o.a);
for(const e of en){const D=EN[e.t];add(D[0],e.x,e.y,e.a,e.fl>0?1:e.s&&e.s!=3&&(e.tm*12&1)?2:0,D[7],D[6]?D[6]+sin(tm*4+e.ph)*2:0,1,e.el)}
for(const o of pr)if(o.k==2)add('spear',o.x,o.y,atan2(o.vy,o.vx),0,1,5);
// player: procedural hero; #rigtest/F4 swaps in the articulated test rig (authored Ashbound legs facing movement + legacy upper body facing aim)
// player: authored Ashbound rig for the Stygian Blade (Phase 2); Spear/Fists keep the procedural hero
if(heroOn()){const hp=heroParts();add(hp,p.x,p.y,p.a+HP.spin,p.fl>0?1:p.hv>0?2:0,1,HP.lift,p.inv>0&&(now*20&1)?.5:1)}else add(RIGT&&MD.ashbound_legs_hip?[{m:'ashbound_legs_hip',a:p.ly-p.a},{m:'pu'+S.cw,o:1}]:'p'+S.cw,p.x,p.y,p.a+(p.spin>0?p.spin*30:0),p.fl>0?1:p.hv>0?2:0,1,p.up>0?4:0,p.inv>0&&(now*20&1)?.5:1);
dl.sort((a,b)=>a[0]-b[0]);const RC=CFG.render,axis=abs(sin(2*cam.r))<2e-4,nst={};for(const d of dl)if(STATIC.has(d[1]))nst[d[1]]=(nst[d[1]]||0)+1;
// rotating camera: share a buffer only for models with >=3 visible instances (pays off in Chase; Close keeps the exact direct path)
for(const[sy,m,sx,a,v,sc,lf,al,el,gh]of dl){
if(gh)stkGhost(gh,sx,sy,a,sc,lf,al);else if(el){if(RC.eliteBuffer)stkElite(m,sx,sy,a,v,sc,lf,al,eo);else{for(const[ox,oy]of[[eo,0],[-eo,0],[0,eo],[0,-eo]])stk(m,sx+ox,sy+oy,a,2,sc,lf);stk(m,sx,sy,a,v,sc,lf,al)}}
else if(RC.cacheStatic&&al==1&&!v&&STATIC.has(m)&&(axis||RC.cacheRotated&&nst[m]>=3))stkStatic(m,sx,sy,a||0,sc,lf);else stk(m,sx,sy,a,v,sc,lf,al)}
wtf();X.lineWidth=3;for(const f of fx)if(!f.k){X.strokeStyle=PAL[f.c];X.globalAlpha=cl(f.t/.15,0,1);X.beginPath();f.w<3?X.arc(f.x,f.y,f.r-2,f.a-f.w,f.a+f.w):X.arc(f.x,f.y,f.r-2,0,7);X.stroke()}
X.globalAlpha=1;rst();const lift=5*cam.sp*cam.z;
for(const o of pr)if(o.k!=2){const[sx,sy]=ws(o.x,o.y),s=o.r*cam.z;X.fillStyle='rgba(0,0,0,.4)';X.fillRect(sx-s/2,sy-s/2,s,s);X.globalAlpha=o.k?.6:1;X.fillStyle=PAL[o.f?13:9];X.fillRect(sx-s,sy-s-lift,s*2,s*2);
X.fillStyle=o.f?PAL[7]:ST[16];X.fillRect(sx-s/2,sy-s/2-lift,s,s);X.globalAlpha=1}
for(const o of pt){const[sx,sy]=ws(o.x,o.y),s=max(1,Math.round((cam.z/RES>1.5?2:1)*RES));X.fillStyle=PAL[o.c];X.fillRect(sx,sy-o.z*cam.sp*cam.z,s,s)}
for(const o of tx){const[sx,sy]=ws(o.x,o.y);txt(o.s,sx/RES,(sy-14*cam.sp*cam.z)/RES-(1-o.t)*12,o.c,1,1)}
hud();if(menu)drawMenu();
else if(st==3){dim(.75);txt('THE STYX DRAGS YOU HOME...',CX,50,6,2,1);txt('DARKNESS EARNED: '+R.dk,CX,85,4,1,1);txt('FELL IN CHAMBER '+R.ch+'   SLAIN: '+R.k,CX,97,7,1,1);if(now-endT>1)txt('PRESS ANY KEY',CX,130,10,1,1)}
else if(st==4){dim(.75);txt('THE WARDEN FALLS',CX,36,10,3,1);txt('YOU HAVE CONQUERED THE DEPTHS',CX,66,7,1,1);const s=R.t|0;
txt('TIME '+(s/60|0)+':'+(s%60<10?'0':'')+s%60,CX,84,13,1,1);txt('SLAIN: '+R.k+'   BOONS: '+R.b.reduce((a,b)=>a+b,0),CX,96,7,1,1);txt('DARKNESS EARNED: '+R.dk,CX,108,4,1,1);if(now-endT>1)txt('PRESS ANY KEY',CX,135,10,1,1)}
else if(paused){dim(.8);txt('PAUSED',CX,30,10,3,1);['WASD MOVE      MOUSE AIM','LEFT CLICK LIGHT ATTACK','RIGHT CLICK HEAVY ATTACK','SHIFT DASH     Q SPECIAL','SPACE CAMERA   E INTERACT','V QUALITY: '+QN(),'ESC RESUME'].forEach((l,i)=>txt(l,CX,64+i*11,7,1,1))}}
function hud(){const m=mhp(),v=VW[view][0];U.fillStyle=PAL[1];U.fillRect(4,4,64,7);U.fillStyle=PAL[5];U.fillRect(5,5,62*cl(p.hp/m,0,1),5);txt(Math.ceil(p.hp)+'/'+m,8,5,7);
for(let i=0;i<mdc();i++){U.fillStyle=PAL[i<p.dc?13:3];U.fillRect(5+i*8,13,6,3)}
U.fillStyle=PAL[3];U.fillRect(5,18,30,3);U.fillStyle=PAL[p.sc>0?4:10];U.fillRect(5,18,30*(1-cl(p.sc/P.special,0,1)),3);txt('Q',38,17,p.sc>0?4:10);
txt(v,SW-4-v.length*4,4,13);txt('DARKNESS '+S.dk,5,24,4);
if(R){txt('OBOLS '+R.ob,5,31,ST[16]);const s='CHAMBER '+R.ch+'/'+CH.length;txt(s,SW-4-s.length*4,11,7);
if(bmx){const h=en.reduce((a,e)=>a+(e.t>4?max(0,e.hp):0),0);U.fillStyle=PAL[1];U.fillRect(59,166,202,6);U.fillStyle=PAL[6];U.fillRect(60,167,200*h/bmx,4);txt(CH[R.ch-1].n||'',CX,159,7,1,1)}}
if(banT>0){U.fillStyle=DIM+'.7)';U.fillRect(0,38,SW,11);txt(ban,CX,41,7,1,1)}
if(near&&!menu){const s=near.k?'E: '+PN[near.k]:'NYX: '+QT[S.runs%QT.length];U.fillStyle=DIM+'.7)';U.fillRect(0,144,SW,11);txt(s,CX,147,near.k?10:13,1,1)}}
function title(){cam.z=1;cam.sp=1;cam.r=0;const r=RES;X.fillStyle=PAL[2];X.fillRect(0,0,GW,GH);X.fillStyle=PAL[1];X.fillRect(0,120*r,GW,60*r);txt('DEPTHS OF STYX',CX,34,5,4,1);txt('DEPTHS OF STYX',CX,32,7,4,1);txt('A DESCENT THROUGH THE UNDERWORLD',CX,62,9,1,1);
stk('warden',CX*r,128*r,now*.8,0,2*r);stk(HERO&&heroReady()?heroPose('blade_idle',now*1e3%800,0):'p0',105*r,130*r,-now,0,1.6*r);stk('shade',215*r,130*r,now*1.3,0,1.6*r);stk('charger',255*r,134*r,now,0,1.3*r);stk('wisp',65*r,126*r,now,0,1.5*r,4);rst();
if(!AST.ok)txt('LOADING...',CX,146,8,1,1);else if(now*2&1)txt('PRESS ANY KEY',CX,146,10,1,1);txt('V: QUALITY '+QN(),CX,174,4,1,1);txt('BEST DEPTH '+S.best+'    RUNS '+S.runs+'    DARKNESS '+S.dk,CX,166,8,1,1)}
// ---- developer metrics (F3 or ` to toggle; #dev in URL starts with it on; #seed=XXXXXXX fixes every run's seed)
const SN=['TITLE','HUB','RUN','DEATH','VICTORY'],MT={fps:0,fm:0,cpu:0,dc:0,n:0,acc:0};
function devHud(){const L=['FPS '+MT.fps+'  FRAME '+MT.fm.toFixed(1)+'MS','CPU '+MT.cpu.toFixed(2)+'MS  DRAWS '+MT.dc,
'ENEMIES '+en.length+'  SHOTS '+pr.length+'  PROPS '+props.length,'PARTICLES '+pt.length+'/'+CFG.fx.maxParticles+'  FX '+(fx.length+tx.length+af.length),
'VIEW '+VW[view][0]+'  RES '+GW+'X'+GH+' '+CFG.res.modes[QI][2],'ASSETS '+AST.n+'/'+ASSETS.length+(AST.err.length?' ERR '+AST.err.length:'')+'  RIG TEST '+(RIGT?'ON':'OFF')+' F4','ELITE OUTLINE '+['DIRECT','CPU BUFFER','GPU BUFFER'][CFG.render.eliteBuffer]+'  F5','HERO '+(heroOn()?HP.an.replace('blade_','').toUpperCase()+' '+(HP.t|0)+'MS '+HP.pose.toUpperCase():S.cw?'PROCEDURAL':heroReady()?'LEGACY':'LEGACY: '+HREADY[0]+(HREADY.length>1?' +'+(HREADY.length-1):''))+'  F6','STATE '+SN[st]+(R?'  CHAMBER '+R.ch+'/'+CH.length:''),'SEED '+(R?sid(R.seed):S.ls?'LAST '+S.ls:'-')+(FSEED!=null?' FIXED':'')];
U.fillStyle=DIM+'.85)';U.fillRect(SW-150,19,148,L.length*7+3);L.forEach((l,i)=>txt(l,SW-148,21+i*7,i<2?11:i<4?7:13))}
// ---- input
function any(){if(!st){if(AST.ok)hub()}else if(st>2&&now-endT>1)hub()}
// ---- quality modes: resize the world canvas only; the UI canvas stays 320x180. Camera values are rescaled so nothing jumps.
const QN=()=>CFG.res.modes[QI][2]+' '+GW+'X'+GH;
function setRes(i,sv){const m=CFG.res.modes[i]||CFG.res.modes[CFG.res.def],o=RES,oh=GH;QI=CFG.res.modes.indexOf(m);GW=m[0];GH=m[1];RES=GW/SW;
cv.width=GW;cv.height=GH;X.imageSmoothingEnabled=false;U.imageSmoothingEnabled=false;cam.z*=RES/o;cam.oy*=GH/oh;cam.py*=GH/oh;cam.ox=GW/2;
drawFloor();fit();if(sv){S.q=QI;save()}}
addEventListener('keydown',e=>{const c=e.code;if(/Space|Arrow|Tab/.test(c))e.preventDefault();
if(CFG.dev.keys.includes(c)){e.preventDefault();if(!e.repeat)DEV^=1;return}
if(c=='F4'){e.preventDefault();if(!e.repeat&&DEV)RIGT^=1;return}
if(c=='F6'){e.preventDefault();if(!e.repeat&&DEV)HERO^=1;return}
if(c=='F5'){e.preventDefault();if(!e.repeat&&DEV)CFG.render.eliteBuffer=(CFG.render.eliteBuffer+1)%3;return}
if(c=='KeyV'){if(!e.repeat)setRes((QI+1)%CFG.res.modes.length,1);return}
if(e.repeat)return;K[c]=1;if(!st||st>2)return any();
if(menu){const n=menu.it.length;if(/KeyW|KeyA|ArrowUp|ArrowLeft/.test(c))menu.sel=(menu.sel+n-1)%n;else if(/KeyS|KeyD|ArrowDown|ArrowRight/.test(c))menu.sel=(menu.sel+1)%n;
else if(/KeyE|Enter|Space/.test(c))menu.it[menu.sel][2]();else if(c=='Escape'&&menu.esc)menu=0;return}
if(c=='Escape')paused=!paused;else if(paused)return;else if(c=='Space')view=(view+1)%3;else if(c=='KeyE')use();else if(c=='KeyQ')special();else if(c.startsWith('Shift'))dash()});
addEventListener('keyup',e=>K[e.code]=0);
addEventListener('blur',()=>{for(const k in K)K[k]=0;M.l=M.r=0});
const mp=e=>{const r=cv.getBoundingClientRect();M.x=(e.clientX-r.left)*SW/r.width;M.y=(e.clientY-r.top)*SH/r.height;if(menu)menu.it.forEach((_,i)=>{if(inr(i))menu.sel=i})};
addEventListener('mousemove',mp);
addEventListener('mousedown',e=>{mp(e);if(!st||st>2)return any();if(menu){if(inr(menu.sel))menu.it[menu.sel][2]();return}if(paused)return;if(e.button==0)M.l=1;if(e.button==2)M.r=1});
addEventListener('mouseup',e=>{if(e.button==0)M.l=0;if(e.button==2)M.r=0});
addEventListener('contextmenu',e=>e.preventDefault());
function fit(){const s=min(innerWidth/SW,innerHeight/SH);for(const c of[cv,uc]){c.style.width=SW*s+'px';c.style.height=SH*s+'px'}}
addEventListener('resize',fit);
setRes({320:0,480:1,640:2}[HQ.get('res')]??S.q);loadAssets();
function frame(t){const c0=performance.now();t/=1e3;const raw=t-now,dt=min(.033,raw||0);now=t;DC=0;
if(BENCH)benchStep(dt);else if((st==1||st==2)&&!menu&&!paused){if(hs>0)hs-=dt;else update(dt)}if(st)camUp(dt);render();
MT.last=performance.now()-c0;MT.raw=raw*1e3;MT.cpu+=(MT.last-MT.cpu)*.1;MT.dc=DC;if(raw>0&&raw<1){MT.fm+=(raw*1e3-MT.fm)*.1;MT.n++;if((MT.acc+=raw)>=.5){MT.fps=Math.round(MT.n/MT.acc);MT.n=MT.acc=0}}
requestAnimationFrame(frame)}
requestAnimationFrame(frame);
</script></body></html>

