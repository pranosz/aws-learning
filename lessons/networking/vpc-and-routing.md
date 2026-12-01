# AWS VPC, Subnets and Route Tables

## Purpose

This lesson explains how the Trail Races Virtual Private Cloud (VPC) is divided into subnets and how route tables determine where network traffic is sent.

The key distinction is:

- A **VPC** is the logically isolated network.
- A **subnet** is an IP address range inside one VPC and one Availability Zone.
- A **route table** contains routing rules for traffic leaving a subnet.
- A **subnet association** selects the route table a subnet uses.

A subnet's name does not make it public or private. Its effective routing configuration determines its role.

## Trail Races VPC

The learning environment is in the Frankfurt AWS Region (`eu-central-1`).

- VPC name: `trail-races-vpc`
- IPv4 CIDR: `10.0.0.0/16`
- IPv6: not configured
- Tenancy: Default

The VPC address range contains the four subnet ranges below.

| Subnet | CIDR | Availability Zone | Intended role |
|---|---|---|---|
| `trail-races-public-a` | `10.0.1.0/24` | `eu-central-1a` | Public |
| `trail-races-public-b` | `10.0.2.0/24` | `eu-central-1b` | Public |
| `trail-races-private-a` | `10.0.11.0/24` | `eu-central-1a` | Private |
| `trail-races-private-b` | `10.0.12.0/24` | `eu-central-1b` | Private |

A `/24` IPv4 subnet contains 256 addresses mathematically. AWS reserves five addresses in each subnet, leaving 251 available for resources.

The `10.0.0.0/16` range is part of the private IPv4 space defined by RFC 1918 (Request for Comments 1918). Private IPv4 addresses are used inside private networks and are not globally routed across the public Internet.

## CIDR notation

CIDR (Classless Inter-Domain Routing) notation identifies an IP network and the size of its network prefix.

For example:

- `10.0.0.0/16` covers `10.0.0.0` through `10.0.255.255`.
- `10.0.1.0/24` covers `10.0.1.0` through `10.0.1.255`.
- `10.0.11.0/24` covers `10.0.11.0` through `10.0.11.255`.

The subnet ranges must fit inside the VPC range and must not overlap one another.

## Route tables

A route table contains destination/target pairs. When a resource sends traffic, the subnet's associated route table is used to choose the next hop.

The Trail Races VPC has an automatically created Main Route Table and a separately created public route table.

### Local route

AWS automatically creates a route for the VPC CIDR:

```text
10.0.0.0/16 -> local
```

This allows resources to route traffic to other addresses inside the same VPC, including resources in different subnets.

For example, a load balancer in a public subnet can route to a backend in a private subnet, provided the relevant security controls allow the connection.

The `local` route does not itself authorize traffic. Security Groups and Network ACLs still affect whether communication is allowed.

### Default route

The route:

```text
0.0.0.0/0 -> target
```

is an IPv4 default route. It matches all IPv4 destinations not matched by a more specific route.

AWS uses the most specific matching route (longest prefix match). Therefore, a destination inside `10.0.0.0/16` uses the `/16` local route rather than the `/0` default route.

## Internet Gateway and public subnets

An Internet Gateway (IGW) provides a target for Internet routing from a VPC. The Trail Races Internet Gateway is named `trail-races-igw` and is attached to `trail-races-vpc`.

The public route table is:

```text
trail-races-public-rt
  10.0.0.0/16 -> local
  0.0.0.0/0  -> trail-races-igw
```

The public subnets `trail-races-public-a` and `trail-races-public-b` are explicitly associated with this route table.

A subnet is considered public when its associated route table has a route to an Internet Gateway. However, a resource in that subnet also needs a public IPv4 address (or another suitable public addressing arrangement) and appropriate security rules to communicate directly with the public IPv4 Internet. The route alone does not make every resource publicly reachable.

## Main Route Table and private subnets

AWS creates one Main Route Table for each VPC.

In the Trail Races VPC, the Main Route Table currently contains only:

```text
10.0.0.0/16 -> local
```

The private subnets `trail-races-private-a` and `trail-races-private-b` have no explicit association with another route table, so AWS associates them implicitly with the Main Route Table.

This means they can route to resources inside the VPC but do not currently have a configured default route to the public Internet.

### Explicit and implicit associations

- **Explicit subnet association**: a subnet is manually associated with a particular route table.
- **Implicit association**: a subnet without an explicit association uses the VPC's Main Route Table.

The AWS console's `Subnets without explicit associations` section lists subnets that have no explicit association. When viewing a non-main route table, those listed subnets are not thereby using that route table; they continue to use the Main Route Table.

## Current Trail Races routing

```text
VPC: trail-races-vpc (10.0.0.0/16)
|
+-- trail-races-public-rt
|     10.0.0.0/16 -> local
|     0.0.0.0/0  -> trail-races-igw
|     Explicit:
|       trail-races-public-a (10.0.1.0/24)
|       trail-races-public-b (10.0.2.0/24)
|
+-- Main Route Table
      10.0.0.0/16 -> local
      Implicit:
        trail-races-private-a (10.0.11.0/24)
        trail-races-private-b (10.0.12.0/24)
```

The default route to the Internet Gateway was initially also present in the Main Route Table. This was identified during the lesson and removed. The Main Route Table now contains only the local route, which restores the intended public/private routing separation.

## NAT Gateway is a separate topic

A private subnet does not need a NAT Gateway merely to communicate with resources inside the same VPC.

If a private workload later needs outbound Internet access, its route table can send the default route to a NAT Gateway placed in a public subnet. The NAT Gateway then uses the public subnet's route to the Internet Gateway.

NAT Gateway has not been created in the Trail Races VPC. Its use, alternatives and cost must be evaluated separately. See [AWS NAT Gateway](nat-gateway.md).

## Security considerations

Routing and authorization are different:

- Route tables determine where traffic can be directed.
- Security Groups control allowed traffic for associated resources.
- Network ACLs provide subnet-level traffic controls.

A public route does not automatically make a resource reachable. Public IP addressing and security rules also matter. Conversely, private addressing and the absence of an Internet route are useful isolation measures, but they do not replace application security or access controls.

## Cost considerations

Creating a VPC, subnets, route tables, route associations and attaching an Internet Gateway does not normally incur hourly charges by itself. Resources such as NAT Gateways, load balancers, EC2 instances and managed databases can incur charges.

For this learning project, evaluate costs before creating paid resources and do not create infrastructure merely to complete a tutorial step.

## Key takeaways

1. A VPC contains subnets; subnets are not nested inside other subnets.
2. A subnet's role is determined by its effective route table, not its name.
3. Every subnet uses one route table: an explicitly associated table or, by default, the Main Route Table.
4. `10.0.0.0/16 -> local` supports routing within the VPC.
5. `0.0.0.0/0 -> Internet Gateway` provides a route toward the Internet, but resources still need suitable public addressing and security rules.
6. The Trail Races public subnets use `trail-races-public-rt`; the private subnets use the Main Route Table.
7. NAT Gateway and VPC Endpoints are not yet deployed and must be evaluated separately.
