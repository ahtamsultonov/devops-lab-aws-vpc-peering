# Submission

Fork URL: https://github.com/ahtamsultonov/devops-lab-aws-vpc-peering

## Files to commit

- [x] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Show the route tables on both sides. Why does peering need a route in each VPC? What would you see if you added only one?

**Your answer:**

*Analytics route table*
- Route table: rtb-0f8bc59a5526d2605
- Destination: 10.1.0.0/16
- Target: pcx-055c675a45d39f1da

*Staging route table*
- Route table: rtb-0198edcb3467286d0
- Destination: 10.2.0.0/16
- Target: pcx-055c675a45d39f1da

*Verified output*
```
[
  [
    ["10.1.0.0/16", "active"]
  ],
  [
    ["10.2.0.0/16", "active"]
  ]
]
```
Each VPC needs a route to the other so traffic can travel in both directions. With only one route, the request might reach the destination, but the response would have no route back, causing the connection to fail.

### Q2. Peering is not transitive. If VPC A peers with B and B peers with C, can A reach C? What would you use instead for ten VPCs?

**Your answer:**

- No. VPC peering is not transitive, so VPC A cannot communicate with VPC C through VPC B, even if both are connected to B. For ten VPCs, I would use AWS Transit Gateway as a central hub. Each VPC connects to the Transit Gateway, making communication between networks easier to manage without creating separate peering connections between every pair of VPCs.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

```
Akhtam@AkhtamSultonov:~/devops-lab-aws-vpc-peering$ 
PASS  no AWS keys in the repository
Your handle: akhtam (the checks look only at resources tagged student=akhtam)
PASS  the two networks exist (staging 10.1.0.0/16 and analytics 10.2.0.0/16)
== The peering ==
PASS  an ACTIVE peering connection joins staging and analytics (requested and accepted)
PASS  the peering connection is tagged student=akhtam (the teardown proof looks for that tag)
== Routes (both directions) ==
PASS  staging has a route to 10.2.0.0/16 through the peering (the reply must find its way back)
PASS  analytics has a route to 10.1.0.0/16 through the peering
== The firewall on the staging server ==
PASS  the staging server accepts exactly one thing: TCP 80 from 10.2.0.0/16
== What the servers say ==
PASS  the analytics server reports peer-http = ok (it just reached the staging server over the peering)

ALL CHECKS PASSED (8/8)
```

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

```
Akhtam@AkhtamSultonov:~/devops-lab-aws-vpc-peering$ 
Checking account 686699774218, region us-east-1, handle akhtam
PASS  no running or stopped server tagged student=akhtam
PASS  no VPC tagged student=akhtam
PASS  no internet gateway or subnet tagged student=akhtam
PASS  no active or pending peering connection tagged student=akhtam
PASS  no role or instance profile clippy-peering-role-akhtam

TEARDOWN VERIFIED (5/5) in account 686699774218

```
