# Kubernetes API load balancer

This stack puts an AWS Network Load Balancer (NLB) in front of the Kubernetes control-plane nodes. The Kubernetes API server is the entry point to the control plane. The NLB makes that entry point one stable address, even when there is more than one controller.

## Traffic flow

```text
kubectl / Kubernetes components
        |
        |  HTTPS / TCP 443
        v
AWS Network Load Balancer
stable public DNS name
        |
        |  TCP forward to port 6443
        v
controller-0 :6443          controller-1 :6443
10.0.1.10                   10.0.1.11
```

The listener accepts connections on port 443. The target group forwards them to port 6443 on healthy controllers. The NLB spreads those connections across the registered targets.

## Why the NLB is there

Without it, every client has to know each controller address:

- controller-0: `10.0.1.10:6443`
- controller-1: `10.0.1.11:6443`

If one controller is down, clients have to switch to the other address themselves. With the NLB, they use one DNS name: `kubernetes-….elb.ap-southeast-1.amazonaws.com`.

The API server speaks TCP/TLS. An NLB works at Layer 4 and forwards those TCP connections. It does not need to understand HTTP. An Application Load Balancer works at Layer 7 and routes HTTP, which this API endpoint does not need.

## Components

| Component | Role |
| --- | --- |
| Load balancer | One stable endpoint for API access |
| Listener | Port where incoming connections are accepted (443) |
| Target group | Which backends receive traffic, and whether they are healthy |
| Target group attachment | Registers each controller IP with the target group |

The NLB is internet-facing. That does not mean the Kubernetes API should be open to everyone. Restrict access with security groups and network policy.
