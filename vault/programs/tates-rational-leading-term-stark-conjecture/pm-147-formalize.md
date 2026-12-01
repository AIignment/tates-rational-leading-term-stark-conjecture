---
id: "pm-147-formalize"
type: step
program: "tates-rational-leading-term-stark-conjecture"
title: "Formalize Tate's rational leading-term Stark conjecture in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 3
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/tates-rational-leading-term-stark-conjecture/#step-pm-147-formalize"
tags:
  - agihome/step
  - agihome/program/tates-rational-leading-term-stark-conjecture
  - agihome/status/verified
---

# Formalize Tate's rational leading-term Stark conjecture in Lean 4

Program: [[programs/tates-rational-leading-term-stark-conjecture/index|Tate's rational leading-term Stark conjecture]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Tate's rational leading-term Stark conjecture: For every finite Galois extension L/K of number fields with group G, let S be any finite set of places of K containing the archimedean and ramified places. Let X be the augmentation kernel of the free Q-module on places of L above S, U=Q tensor_Z O_(L,S)^*, and f:X->U any Q[G]-isomorphism. Define lambda:R tensor U->R tensor X by lambda(u)=-sum_w log|u|_w w, using product-formula normalized absolute values. For each irreducible complex character chi of G, set R_S(chi,f)=det_C(lambda f acting by postcomposition on Hom_C[G](V_(dual chi),C tensor X)) and A_S(chi,f)=R_S(chi,f)/L_S^*(0,chi), where L_S^* is the first nonzero Laurent coefficient of the S-truncated Artin L-function and an empty determinant is1. Is A_S(chi,f) in Q(chi), with sigma(A_S(chi,f))=A_S(chi^sigma,f) for every sigma in Aut(C)?

## Dependencies

### Unlocks

- [[programs/tates-rational-leading-term-stark-conjecture/pm-147-frontier|Map barriers, subcases & attack frontier for Tate's rational leading-term Stark conjecture]]
- [[programs/tates-rational-leading-term-stark-conjecture/frt_9a9e9530c7dc|Push the frontier: Tate's rational leading-term Stark conjecture]]

<!-- agihome:end -->

## Notes
