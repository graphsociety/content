---
view: skills-fullscreen
comments: false
title: Skill tree
description: Everything Graph Society works on, from arithmetic up to computing in matter, drawn as one tree.
hide:
 - title
 - created
 - updated
 - readtime
 - breadcrumb
---

```json skill-tree
{
  "meta": {
    "title": "Accession of Skills",
    "ref": "Graph Society",
    "points": 6,
    "motto": "Change the graph, change the world."
  },
  "roots": [
    {
      "id": "arithmetic",
      "name": "Arithmetic",
      "glyph": "+",
      "cost": 1,
      "status": "mastered",
      "summary": "Counting, carrying and the long patience of division.",
      "children": [
        {
          "id": "algebra",
          "name": "Algebra",
          "glyph": "x",
          "cost": 1,
          "status": "mastered",
          "summary": "Letters that stand for numbers you have not met yet.",
          "children": [
            {
              "id": "functions",
              "name": "Functions",
              "glyph": "f",
              "cost": 1,
              "status": "mastered",
              "summary": "One input, one output, and a graph that says the rest."
            }
          ]
        }
      ]
    },
    {
      "id": "geometry",
      "name": "Geometry",
      "glyph": "△",
      "cost": 1,
      "status": "mastered",
      "summary": "Compass, straightedge and the proofs they draw.",
      "children": [
        {
          "id": "trigonometry",
          "name": "Trigonometry",
          "glyph": "θ",
          "cost": 1,
          "status": "mastered",
          "summary": "Triangles turned into waves."
        }
      ]
    },
    {
      "id": "probability",
      "name": "Probability",
      "glyph": "ℙ",
      "cost": 1,
      "status": "mastered",
      "summary": "Measuring what has not happened yet.",
      "children": [
        {
          "id": "statistics",
          "name": "Statistics",
          "glyph": "σ",
          "cost": 1,
          "status": "learning",
          "progress": 0.6,
          "summary": "Measuring what already happened, and how sure to be about it."
        }
      ]
    },
    {
      "id": "logic",
      "name": "Logic",
      "glyph": "⊢",
      "cost": 1,
      "status": "mastered",
      "summary": "What follows, and what only seems to."
    },
    {
      "id": "lab-practice",
      "name": "Lab practice",
      "glyph": "⚗",
      "cost": 1,
      "status": "mastered",
      "summary": "Notebooks, gloves, labels and writing down the failed run too.",
      "children": [
        {
          "id": "whmis",
          "name": "WHMIS",
          "glyph": "⚠",
          "cost": 1,
          "status": "mastered",
          "note": "backlog/whmis",
          "summary": "Read the safety data sheet before the bottle, not after."
        }
      ]
    }
  ],
  "trunk": {
    "id": "physical-computation",
    "name": "Physical Computation",
    "glyph": "∮",
    "cost": 1,
    "status": "mastered",
    "summary": "Computation that emerges from matter rather than being imposed on it.",
    "note": "backlog/information-physics",
    "children": [
      {
        "id": "mathematics",
        "code": "MA",
        "name": "Mathematics",
        "glyph": "∫",
        "cost": 1,
        "status": "mastered",
        "requires": [
          "functions"
        ],
        "summary": "The notation the rest of the tree is written in.",
        "children": [
          {
            "id": "calculus",
            "name": "Calculus",
            "glyph": "∂",
            "cost": 1,
            "status": "mastered",
            "requires": [
              "trigonometry"
            ],
            "summary": "Change, accumulated.",
            "children": [
              {
                "id": "differential-equations",
                "name": "Differential equations",
                "glyph": "ẋ",
                "cost": 2,
                "status": "learning",
                "progress": 0.45,
                "summary": "Laws written as rates. Most of physics lives here.",
                "children": [
                  {
                    "id": "dynamical-systems",
                    "name": "Dynamical systems",
                    "glyph": "Φ",
                    "cost": 2,
                    "summary": "Flows, attractors and the geometry of what a system will do.",
                    "children": [
                      {
                        "id": "bifurcations",
                        "name": "Bifurcations",
                        "glyph": "⋔",
                        "cost": 2,
                        "summary": "Where turning one knob slowly makes everything change at once.",
                        "children": [
                          {
                            "id": "catastrophe-theory",
                            "name": "Catastrophe theory",
                            "glyph": "⨳",
                            "cost": 3,
                            "note": "backlog/catastrophe-theory",
                            "summary": "Seven elementary ways for a smooth system to jump."
                          }
                        ]
                      },
                      {
                        "id": "synchronization",
                        "name": "Synchronization",
                        "glyph": "ω",
                        "cost": 2,
                        "note": "backlog/kuramoto-model",
                        "summary": "Coupled oscillators agreeing on a rhythm, as in the Kuramoto model."
                      },
                      {
                        "id": "chaos",
                        "name": "Chaos",
                        "glyph": "λ",
                        "cost": 2,
                        "summary": "Deterministic, bounded, and still not predictable."
                      }
                    ]
                  }
                ]
              },
              {
                "id": "linear-algebra",
                "name": "Linear algebra",
                "glyph": "⊗",
                "cost": 1,
                "status": "learning",
                "progress": 0.7,
                "summary": "Vectors, matrices and the eigenvalues hiding in every readout.",
                "children": [
                  {
                    "id": "spectral-methods",
                    "name": "Spectral methods",
                    "glyph": "ŝ",
                    "cost": 2,
                    "summary": "Fourier, eigen-decompositions and listening to a signal by frequency."
                  }
                ]
              }
            ]
          },
          {
            "id": "probability-theory",
            "name": "Probability theory",
            "glyph": "Ω",
            "cost": 2,
            "requires": [
              "probability"
            ],
            "summary": "Measure, expectation and the law of large numbers.",
            "children": [
              {
                "id": "stochastic-processes",
                "name": "Stochastic processes",
                "glyph": "ξ",
                "cost": 2,
                "summary": "Random walks, Markov chains and noise with memory.",
                "children": [
                  {
                    "id": "statistical-inference",
                    "name": "Statistical inference",
                    "glyph": "β",
                    "cost": 2,
                    "requires": [
                      "statistics"
                    ],
                    "summary": "Learning a model's parameters from data you did not choose."
                  }
                ]
              },
              {
                "id": "information-theory",
                "name": "Information theory",
                "glyph": "H",
                "cost": 2,
                "summary": "Entropy, channels and how much a measurement can tell you."
              }
            ]
          },
          {
            "id": "graph-theory",
            "name": "Graph theory",
            "glyph": "G",
            "cost": 1,
            "status": "mastered",
            "summary": "Vertices, edges and the paths between them.",
            "children": [
              {
                "id": "network-science",
                "name": "Network science",
                "glyph": "⋈",
                "cost": 2,
                "status": "learning",
                "progress": 0.35,
                "summary": "Degree distributions, small worlds and what real networks have in common.",
                "children": [
                  {
                    "id": "percolation",
                    "name": "Percolation",
                    "glyph": "℘",
                    "cost": 2,
                    "summary": "The density at which a random network suddenly conducts."
                  }
                ]
              }
            ]
          },
          {
            "id": "formal-logic",
            "name": "Formal logic",
            "glyph": "⊨",
            "cost": 1,
            "status": "mastered",
            "requires": [
              "logic"
            ],
            "summary": "Syntax, semantics and the gap between them.",
            "children": [
              {
                "id": "non-monotonic-logic",
                "name": "Non-monotonic logic",
                "glyph": "⊭",
                "cost": 2,
                "status": "learning",
                "progress": 0.5,
                "note": "backlog/non-monotonic-logic",
                "summary": "Reasoning that takes conclusions back when new facts arrive.",
                "children": [
                  {
                    "id": "autoepistemic-logic",
                    "name": "Autoepistemic logic",
                    "glyph": "□",
                    "cost": 2,
                    "status": "learning",
                    "progress": 0.3,
                    "note": "backlog/autoepistemic-logic",
                    "summary": "A reasoner that can say what it does not know."
                  },
                  {
                    "id": "circumscription",
                    "name": "Circumscription",
                    "glyph": "◯",
                    "cost": 2,
                    "note": "backlog/circumscription",
                    "summary": "Assume nothing is abnormal unless you have to."
                  }
                ]
              }
            ]
          }
        ]
      },
      {
        "id": "physics",
        "code": "PH",
        "name": "Physics",
        "glyph": "ħ",
        "cost": 1,
        "status": "mastered",
        "requires": [
          "calculus"
        ],
        "summary": "What matter does when nobody is computing it.",
        "children": [
          {
            "id": "classical-mechanics",
            "name": "Classical mechanics",
            "glyph": "F",
            "cost": 1,
            "status": "mastered",
            "summary": "Forces, energy and the Lagrangian that summarizes both."
          },
          {
            "id": "electromagnetism",
            "name": "Electromagnetism",
            "glyph": "∇",
            "cost": 2,
            "status": "learning",
            "progress": 0.4,
            "summary": "Maxwell's four lines and everything wired through them.",
            "children": [
              {
                "id": "circuit-theory",
                "name": "Circuit theory",
                "glyph": "Ω",
                "cost": 1,
                "status": "learning",
                "progress": 0.55,
                "summary": "Kirchhoff's laws, impedance and the lumped-element lie that works."
              }
            ]
          },
          {
            "id": "statistical-mechanics",
            "name": "Statistical mechanics",
            "glyph": "Z",
            "cost": 2,
            "requires": [
              "probability-theory"
            ],
            "summary": "Temperature as a statement about counting.",
            "children": [
              {
                "id": "phase-transitions",
                "name": "Phase transitions",
                "glyph": "Tc",
                "cost": 2,
                "summary": "Order parameters, critical points and universality.",
                "children": [
                  {
                    "id": "self-organized-criticality",
                    "name": "Self-organized criticality",
                    "glyph": "∿",
                    "cost": 3,
                    "summary": "Systems that tune themselves to the edge without being asked."
                  }
                ]
              },
              {
                "id": "thermodynamics-of-computation",
                "name": "Thermodynamics of computation",
                "glyph": "kT",
                "cost": 3,
                "requires": [
                  "information-theory"
                ],
                "note": "backlog/free-energy",
                "summary": "Landauer's bound: erasing a bit costs heat."
              }
            ]
          },
          {
            "id": "quantum-mechanics",
            "name": "Quantum mechanics",
            "glyph": "ψ",
            "cost": 3,
            "requires": [
              "linear-algebra"
            ],
            "summary": "Amplitudes, operators and measurement.",
            "children": [
              {
                "id": "solid-state-physics",
                "name": "Solid-state physics",
                "glyph": "k",
                "cost": 3,
                "note": "backlog/semiconductor",
                "summary": "Bands, gaps and why silicon behaves."
              }
            ]
          }
        ]
      },
      {
        "id": "chemistry",
        "code": "CH",
        "name": "Chemistry",
        "glyph": "⌬",
        "cost": 1,
        "status": "mastered",
        "requires": [
          "lab-practice"
        ],
        "summary": "Bonds made and broken on purpose.",
        "children": [
          {
            "id": "electrochemistry",
            "name": "Electrochemistry",
            "glyph": "E°",
            "cost": 2,
            "status": "learning",
            "progress": 0.25,
            "note": "backlog/electrode",
            "summary": "Where electrons leave the wire and enter the solution.",
            "children": [
              {
                "id": "ion-migration",
                "name": "Ion migration & redox",
                "glyph": "⇌",
                "cost": 2,
                "summary": "Ions that move under a field and leave a filament behind."
              }
            ]
          },
          {
            "id": "polymer-chemistry",
            "name": "Polymer chemistry",
            "glyph": "n",
            "cost": 2,
            "summary": "Long chains, entanglement and crosslinks.",
            "children": [
              {
                "id": "hydrogels",
                "name": "Hydrogels",
                "glyph": "≋",
                "cost": 2,
                "summary": "A polymer net that holds water and lets ions through.",
                "children": [
                  {
                    "id": "rheology",
                    "name": "Rheology",
                    "glyph": "η",
                    "cost": 2,
                    "note": "backlog/rheology",
                    "summary": "How soft matter flows, and how it remembers being pushed."
                  }
                ]
              }
            ]
          },
          {
            "id": "colloid-chemistry",
            "name": "Colloid chemistry",
            "glyph": "∘",
            "cost": 2,
            "summary": "Particles too small to sink and too big to dissolve."
          },
          {
            "id": "argyria",
            "name": "Argyria",
            "glyph": "Ag",
            "cost": 1,
            "status": "mastered",
            "note": "backlog/argyria",
            "summary": "Know what silver does to skin before handling it by the gram.",
            "children": [
              {
                "id": "silver-nanowire-synthesis",
                "name": "Silver nanowire synthesis",
                "glyph": "⫴",
                "cost": 3,
                "requires": [
                  "colloid-chemistry"
                ],
                "summary": "The polyol process: silver nitrate, ethylene glycol, PVP and heat."
              }
            ]
          }
        ]
      },
      {
        "id": "reservoirs",
        "code": "RC",
        "name": "Reservoirs",
        "glyph": "ρ",
        "cost": 1,
        "leader": true,
        "status": "learning",
        "progress": 0.4,
        "note": "backlog/reservoir-computing",
        "summary": "Train as little as possible, as close to the matter as possible.",
        "children": [
          {
            "id": "echo-state-networks",
            "name": "Echo state networks",
            "glyph": "W",
            "cost": 2,
            "requires": [
              "linear-algebra"
            ],
            "summary": "A fixed random recurrent net and a trained linear readout.",
            "children": [
              {
                "id": "physical-reservoirs",
                "name": "Physical reservoir computing",
                "glyph": "℞",
                "cost": 3,
                "requires": [
                  "dynamical-systems"
                ],
                "note": "backlog/physical-learning-systems",
                "summary": "Replace the random network with a bucket of water, a laser or a gel.",
                "children": [
                  {
                    "id": "nanowire-reservoirs",
                    "name": "Nanowire network reservoirs",
                    "glyph": "≀",
                    "cost": 3,
                    "requires": [
                      "nanowire-networks",
                      "multielectrode-arrays"
                    ],
                    "note": "backlog/nanonetwork",
                    "summary": "A tangle of silver nanowires whose junctions remember the current.",
                    "children": [
                      {
                        "id": "in-materio-learning",
                        "name": "In-materio learning",
                        "glyph": "μ",
                        "cost": 4,
                        "requires": [
                          "memristive-materials",
                          "statistical-inference"
                        ],
                        "summary": "Let the material adapt its own weights. Feed what adapts.",
                        "children": [
                          {
                            "id": "fellow",
                            "name": "Fellow of the Society",
                            "glyph": "∯",
                            "cost": 5,
                            "capstone": true,
                            "requires": [
                              "self-organized-criticality",
                              "thermodynamics-of-computation"
                            ],
                            "summary": "Build a material that computes, measure it honestly, and publish the failures."
                          }
                        ]
                      }
                    ]
                  }
                ]
              }
            ]
          },
          {
            "id": "neuromorphic-computing",
            "name": "Neuromorphic computing",
            "glyph": "ν",
            "cost": 3,
            "requires": [
              "circuit-theory"
            ],
            "summary": "Spikes, synapses and hardware that forgets on schedule."
          }
        ]
      },
      {
        "id": "materials",
        "code": "MS",
        "name": "Materials",
        "glyph": "▦",
        "cost": 1,
        "requires": [
          "chemistry"
        ],
        "summary": "Structure, processing, properties, performance.",
        "children": [
          {
            "id": "crystallography",
            "name": "Crystallography",
            "glyph": "⬡",
            "cost": 2,
            "summary": "Lattices, Miller indices and the patterns X-rays leave."
          },
          {
            "id": "thin-films",
            "name": "Thin films",
            "glyph": "≡",
            "cost": 2,
            "summary": "Sputter, spin-coat, anneal, and measure the thickness twice.",
            "children": [
              {
                "id": "memristive-materials",
                "name": "Memristive materials",
                "glyph": "M",
                "cost": 3,
                "requires": [
                  "ion-migration"
                ],
                "summary": "Resistance that depends on the history of charge that passed through."
              }
            ]
          },
          {
            "id": "characterization",
            "name": "Characterization",
            "glyph": "⌕",
            "cost": 2,
            "summary": "SEM, XRD, UV-Vis: proving you made what you think you made."
          }
        ]
      },
      {
        "id": "nanotech",
        "code": "NT",
        "name": "Nanotech",
        "glyph": "nm",
        "cost": 1,
        "requires": [
          "chemistry"
        ],
        "summary": "Engineering at the scale where surfaces outnumber insides.",
        "children": [
          {
            "id": "self-assembly",
            "name": "Self-assembly",
            "glyph": "⁂",
            "cost": 2,
            "note": "backlog/self-assembly",
            "summary": "Set the conditions and let the parts arrange themselves."
          },
          {
            "id": "nanowire-networks",
            "name": "Nanowire networks",
            "glyph": "⧖",
            "cost": 3,
            "requires": [
              "silver-nanowire-synthesis",
              "percolation"
            ],
            "summary": "Random wires on a substrate, above the percolation threshold."
          },
          {
            "id": "lithography",
            "name": "Lithography",
            "glyph": "▤",
            "cost": 3,
            "summary": "Masks, resists and the patience of a cleanroom."
          }
        ]
      },
      {
        "id": "instruments",
        "code": "IN",
        "name": "Instruments",
        "glyph": "⊕",
        "cost": 1,
        "status": "mastered",
        "summary": "If you cannot measure it, you only believe it.",
        "children": [
          {
            "id": "electronics",
            "name": "Electronics",
            "glyph": "⏚",
            "cost": 1,
            "status": "learning",
            "progress": 0.5,
            "summary": "Op-amps, ground loops and the oscilloscope that tells you which.",
            "children": [
              {
                "id": "pcb-design",
                "name": "PCB design",
                "glyph": "⊞",
                "cost": 2,
                "note": "backlog/kicad",
                "summary": "Schematics to copper in KiCad."
              },
              {
                "id": "source-measure",
                "name": "Source-measure units",
                "glyph": "I",
                "cost": 2,
                "summary": "Force a voltage, read a current, sweep and repeat."
              }
            ]
          },
          {
            "id": "multielectrode-arrays",
            "name": "Multielectrode arrays",
            "glyph": "⁘",
            "cost": 3,
            "requires": [
              "pcb-design"
            ],
            "note": "backlog/electrode-array",
            "summary": "Many electrodes on one substrate, read out channel by channel."
          },
          {
            "id": "data-acquisition",
            "name": "Data acquisition",
            "glyph": "≈",
            "cost": 2,
            "summary": "Sampling rates, aliasing and the readout chain."
          }
        ]
      },
      {
        "id": "software",
        "code": "SW",
        "name": "Software",
        "glyph": "λ",
        "cost": 1,
        "status": "mastered",
        "summary": "The instrument you can rebuild every afternoon.",
        "children": [
          {
            "id": "python",
            "name": "Python",
            "glyph": "Py",
            "cost": 1,
            "status": "mastered",
            "summary": "The lab's common tongue.",
            "children": [
              {
                "id": "numpy-scipy",
                "name": "NumPy & SciPy",
                "glyph": "Σ",
                "cost": 1,
                "status": "mastered",
                "summary": "Arrays, solvers and fast loops you do not write yourself.",
                "children": [
                  {
                    "id": "simulation",
                    "name": "Simulation",
                    "glyph": "∆t",
                    "cost": 2,
                    "status": "learning",
                    "progress": 0.2,
                    "requires": [
                      "differential-equations"
                    ],
                    "summary": "Integrate the equations before you build the thing."
                  }
                ]
              }
            ]
          },
          {
            "id": "web",
            "name": "Web",
            "glyph": "◎",
            "cost": 1,
            "status": "mastered",
            "summary": "HTML, CSS, JavaScript and the servers behind them.",
            "children": [
              {
                "id": "quartz",
                "name": "Quartz",
                "glyph": "◇",
                "cost": 1,
                "status": "mastered",
                "summary": "This site: notes as a garden, published from Markdown."
              },
              {
                "id": "browser-data-tools",
                "name": "In-browser data tools",
                "glyph": "⌗",
                "cost": 1,
                "status": "learning",
                "progress": 0.2,
                "summary": "Analyzers that run where the data already is."
              }
            ]
          },
          {
            "id": "systems-programming",
            "name": "Systems programming",
            "glyph": "∗",
            "cost": 2,
            "status": "learning",
            "progress": 0.35,
            "note": "backlog/os",
            "summary": "Memory, processes and the operating system underneath."
          }
        ]
      },
      {
        "id": "computation",
        "code": "CO",
        "name": "Computation",
        "glyph": "∀",
        "cost": 1,
        "status": "mastered",
        "requires": [
          "formal-logic"
        ],
        "summary": "What can be computed, and what it costs.",
        "children": [
          {
            "id": "algorithms",
            "name": "Algorithms",
            "glyph": "O",
            "cost": 1,
            "status": "mastered",
            "summary": "Sorting, searching and graphs walked with care.",
            "children": [
              {
                "id": "complexity",
                "name": "Complexity",
                "glyph": "P",
                "cost": 2,
                "status": "learning",
                "progress": 0.3,
                "summary": "Which problems get harder faster than the machines get bigger."
              }
            ]
          },
          {
            "id": "agentic-workflows",
            "name": "Agentic workflows",
            "glyph": "α",
            "cost": 1,
            "status": "mastered",
            "summary": "Models that use tools, checked by people who read the diff."
          },
          {
            "id": "machine-learning",
            "name": "Machine learning",
            "glyph": "∇L",
            "cost": 2,
            "status": "learning",
            "progress": 0.45,
            "requires": [
              "linear-algebra"
            ],
            "summary": "Fitting functions by gradient, and knowing when not to.",
            "children": [
              {
                "id": "physical-learning",
                "name": "Physical learning systems",
                "glyph": "ℓ",
                "cost": 3,
                "requires": [
                  "statistical-mechanics"
                ],
                "note": "backlog/physical-learning-systems",
                "summary": "Networks that learn through local physical rules instead of backpropagation."
              }
            ]
          },
          {
            "id": "unconventional-computing",
            "name": "Unconventional computing",
            "glyph": "∾",
            "cost": 2,
            "summary": "Slime moulds, droplets, DNA and other substrates that compute."
          }
        ]
      }
    ]
  }
}
```
