On this page, we provide additional information on quantifying the equality of two models within the PCM (Palladio Component Model) universe. We use the Jaccard Coefficient (https://en.wikipedia.org/wiki/Jaccard_index) as a metric and define sophisticated equality criteria to be able to apply the JC. We used the described approach in the following papers:

**2023**: [Manar Mazkatli, David Monschein, Martin Armbruster, Robert Heinrich, and Anne Koziolek; [Continuous Integration of Architectural Performance Models with Parametric Dependencies –The Cipm Approach](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4232759)

**2021**: David Monschein, Manar Mazkatli, Robert Heinrich, and Anne Koziolek; [Enabling consistency between software artefacts for software adaption and evolution]( https://sdqweb.ipd.kit.edu/publications/pdfs/Monschein_ICSA21.pdf).

## General
Since the models are sets of elements, we can also perform intersection and union operations on them. For that, we need to define criteria that indicate whether two elements of the same type are equal. Therefore, we included all model properties in the matching criteria that could potentially influence its behavior during simulations. In particular, references to other model elements are checked by delegating the equality evaluation to the criteria defined for the referenced type. Consequently, it is ensured that the final JC incorporates the structure and the interconnection of different models. The approach is described in more detail below along with the associated code.

## PCM System Model Comparison
The following code is part of the [PCMSystemComparator class](https://github.com/CIPM-tools/CIPM-Pipeline/blob/master/cipm.consistency.root/cipm.consistency.tools.evaluation.accuracy/src/main/java/cipm/consistency/tools/evaluation/accuracy/models/util/PCMSystemComparator.java):
```java
public class PCMSystemComparator {
    // JACCARD COEFFICIENT
    public double compareSystems(System actual, System expected) {
        SystemComparatorState result = processComposition(actual, expected);
        double rA = (double) result.matches / (double)(result.comparisons + result
            .additionals);
        SystemComparatorState resultB = processComposition(expected, actual);
        double rB = (double) resultB.matches / (double)(resultB.comparisons +
            resultB.additionals);
        return Math.min(rA, rB);
    }
    private SystemComparatorState processComposition(
        ComposedProvidingRequiringEntity actual,
        ComposedProvidingRequiringEntity expected) {
        Map < String,
            List < Identifier >> conformingObjects = new HashMap < > ();
        // 1. get conforming objects for all
        for (AssemblyContext ac: expected
            .getAssemblyContexts__ComposedStructure()) {
            conformingObjects.put(ac.getId(), actual
                .getAssemblyContexts__ComposedStructure().stream().filter(acc - >
                    assemblysEqual(ac, acc)).collect(Collectors.toList()));
        }
        for (ProvidedRole provRole: expected
            .getProvidedRoles_InterfaceProvidingEntity()) {
            conformingObjects.put(provRole.getId(), actual
                .getProvidedRoles_InterfaceProvidingEntity().stream().filter(
                    provRoleI - > providingRolesEqual(provRoleI, provRole)).collect(
                    Collectors.toList()));
        }
        for (RequiredRole reqRole: expected
            .getRequiredRoles_InterfaceRequiringEntity()) {
            conformingObjects.put(reqRole.getId(), actual
                .getRequiredRoles_InterfaceRequiringEntity().stream().filter(
                    reqRoleI - > requiredRolesEqual(reqRoleI, reqRole)).collect(
                    Collectors.toList()));
        }
        for (Connector conn: expected.getConnectors__ComposedStructure()) {
            conformingObjects.put(conn.getId(), actual
                .getConnectors__ComposedStructure().stream().filter(connI - >
                    connectorEqual(connI, conn)).collect(Collectors.toList()));
        }
        // 2. calculate max matching set
        SystemComparatorState state = new SystemComparatorState(0, 0, 0,
            new HashSet < > ());
        conformingObjects.entrySet().forEach(e - > {
            state.comparisons++;
            if (e.getValue().size() > 0) {
                Identifier selected = e.getValue().stream().filter(i - > !state
                    .consumedElements.contains(i.getId())).findFirst().orElse(
                    null);
                if (selected != null) {
                    state.matches++;
                    state.consumedElements.add(selected.getId());
                } else {
                    log.info(
                        "Failed to find a corresponding [equal] model element for element with ID: '" +
                        e.getKey() + "'");
                }
            }
        });
        state.additionals = (state.comparisons - state.matches) * 2;
        // 4. log not conforming elements
        conformingObjects.entrySet().stream().filter(f - > f.getValue().size() ==
            0).forEach(e - > {
            log.info(
                "Failed to find a corresponding [equal] model element for element with ID: '" +
                e.getKey() + "'");
        });
        return state;
    }
    private boolean assemblysEqual(AssemblyContext ac, AssemblyContext acc) {
        return acc.getEncapsulatedComponent__AssemblyContext().getId().equals(ac
            .getEncapsulatedComponent__AssemblyContext().getId());
    }
    private boolean connectorEqual(Connector connI, Connector conn) {
        if (connI.getClass().equals(conn.getClass())) {
            if (connI instanceof ProvidedDelegationConnector &&
                conn instanceof ProvidedDelegationConnector) {
                ProvidedDelegationConnector pdr1 = (
                    ProvidedDelegationConnector) connI;
                ProvidedDelegationConnector pdr2 = (ProvidedDelegationConnector) conn;
                return providingRolesEqual(pdr1
                        .getInnerProvidedRole_ProvidedDelegationConnector(), pdr2
                        .getInnerProvidedRole_ProvidedDelegationConnector()) &&
                    providingRolesEqual(pdr1
                        .getOuterProvidedRole_ProvidedDelegationConnector(), pdr2
                        .getOuterProvidedRole_ProvidedDelegationConnector()) &&
                    assemblysEqual(pdr1
                        .getAssemblyContext_ProvidedDelegationConnector(), pdr2
                        .getAssemblyContext_ProvidedDelegationConnector());
            } else if (connI instanceof RequiredDelegationConnector &&
                conn instanceof RequiredDelegationConnector) {
                RequiredDelegationConnector rdr1 = (
                    RequiredDelegationConnector) connI;
                RequiredDelegationConnector rdr2 = (RequiredDelegationConnector) conn;
                return requiredRolesEqual(rdr1
                        .getInnerRequiredRole_RequiredDelegationConnector(), rdr2
                        .getInnerRequiredRole_RequiredDelegationConnector()) &&
                    requiredRolesEqual(rdr1
                        .getOuterRequiredRole_RequiredDelegationConnector(), rdr2
                        .getOuterRequiredRole_RequiredDelegationConnector()) &&
                    assemblysEqual(rdr1
                        .getAssemblyContext_RequiredDelegationConnector(), rdr2
                        .getAssemblyContext_RequiredDelegationConnector());
            } else if (connI instanceof AssemblyConnector &&
                conn instanceof AssemblyConnector) {
                AssemblyConnector ac1 = (AssemblyConnector) connI;
                AssemblyConnector ac2 = (AssemblyConnector) conn;
                return providingRolesEqual(ac1.getProvidedRole_AssemblyConnector(),
                        ac2.getProvidedRole_AssemblyConnector()) && requiredRolesEqual(ac1
                        .getRequiredRole_AssemblyConnector(), ac2
                        .getRequiredRole_AssemblyConnector()) && assemblysEqual(ac1
                        .getProvidingAssemblyContext_AssemblyConnector(), ac2
                        .getProvidingAssemblyContext_AssemblyConnector()) &&
                    assemblysEqual(ac1.getRequiringAssemblyContext_AssemblyConnector(),
                        ac2.getRequiringAssemblyContext_AssemblyConnector());
            }
        }
        return false;
    }
    private boolean requiredRolesEqual(RequiredRole r, RequiredRole rr) {
        if (r.getClass().equals(rr.getClass())) {
            if (rr instanceof OperationRequiredRole) {
                return ((OperationRequiredRole) rr)
                    .getRequiredInterface__OperationRequiredRole().getId().equals(((
                            OperationRequiredRole) r)
                        .getRequiredInterface__OperationRequiredRole().getId());
            } else if (rr instanceof InfrastructureProvidedRole) {
                return ((InfrastructureRequiredRole) rr)
                    .getRequiredInterface__InfrastructureRequiredRole().getId().equals((
                            (InfrastructureRequiredRole) r)
                        .getRequiredInterface__InfrastructureRequiredRole().getId());
            }
        }
        return false;
    }
    private boolean providingRolesEqual(ProvidedRole p, ProvidedRole pr) {
        if (pr.getClass().equals(p.getClass())) {
            if (pr instanceof OperationProvidedRole) {
                return ((OperationProvidedRole) pr)
                    .getProvidedInterface__OperationProvidedRole().getId().equals(((
                            OperationProvidedRole) p)
                        .getProvidedInterface__OperationProvidedRole().getId());
            } else if (pr instanceof InfrastructureProvidedRole) {
                return ((InfrastructureProvidedRole) pr)
                    .getProvidedInterface__InfrastructureProvidedRole().getId().equals((
                            (InfrastructureProvidedRole) p)
                        .getProvidingEntity_ProvidedRole().getId());
            }
        }
        return false;
    }
    @NoArgsConstructor
    private static class SystemComparatorState {
        int matches = 0;
        int comparisons = 0;
        int additionals = 0;
        Set < String > consumedElements = Sets.newHashSet();
        public SystemComparatorState(int matches, int comparisons, int additionals,
            Set < String > consumedElements) {
            super();
            this.matches = matches;
            this.comparisons = comparisons;
            this.consumedElements = consumedElements;
            this.additionals = additionals;
        }
        protected SystemComparatorState clone() {
            return new SystemComparatorState(matches, comparisons, additionals,
                new HashSet < > (consumedElements));
        }
    }
}
```

The provided code is an implementation of the `PCMSystemComparator `class that contains a method named `compareSystems `which returns a double value representing the Jaccard coefficient between two PCM (Palladio Component Model) systems. The Jaccard coefficient is a similarity metric used to compare the similarity and diversity of sample sets, in this case, two PCM systems.

The method `compareSystems `takes two PCM systems (actual and expected) as input and returns a double value that represents the similarity between the two systems. It does so by first using the `processComposition `method to compare the two systems' composition structures, assembly contexts, provided roles, required roles, and connectors, and determine the number of matching, non-matching, and additional elements between the two systems. It then calculates the Jaccard coefficient based on the number of matching, non-matching, and additional elements, and returns the smaller of the two resulting values (i.e., `rA` and `rB`).

The `processComposition `method first initializes a hashmap (`conformingObjects`) to store the elements that conform to each other and a SystemComparatorState object (`state`) to store the matching, non-matching, and additional elements. It then loops through each assembly context, provided role, required role, and connector of the expected PCM system and tries to find a corresponding element in the actual PCM system that matches it. If a corresponding element is found, it is added to the `conformingObjects `hashmap. The method then loops through the hashmap to determine the number of matching, non-matching, and additional elements and updates the `state `object accordingly. Finally, the method logs any non-conforming elements.

In summary, the `PCMSystemComparator `class provides a way to compare the composition structures, assembly contexts, provided roles, required roles, and connectors of two PCM systems and determine their similarity using the Jaccard coefficient.

## PCM Allocation & Resource Environment Model Comparison
Allocation Model and Resource Environment Model are strongly interconnected and therefore we evaluate them together for equality. In other words, the Allocation Model references containers of the Resource Environment Model and specifies the deployment of services. In this case, we consider the Allocation Model as a top level element, which is used as starting point for evaluating equality criteria.

The following code is part of the [PCMDeploymentComparator class](https://github.com/CIPM-tools/CIPM-Pipeline/blob/master/cipm.consistency.root/cipm.consistency.tools.evaluation.accuracy/src/main/java/cipm/consistency/tools/evaluation/accuracy/models/util/PCMDeploymentComparator.java):
```java
public class PCMDeploymentComparator {
    // JACCARD COEFFICIENT
    public double compareAllocations(Allocation actual, Allocation expected) {
        Map < ResourceContainer, ResourceContainer > actualToExpectedMapping = Maps.newHashMap();
        int matches = 0;
        int comparisons = 0;
        for (AllocationContext ac1: actual.getAllocationContexts_Allocation()) {
            boolean any = expected.getAllocationContexts_Allocation().stream()
                .anyMatch(ac2 - > allocationContextEqual(ac1, ac2, actualToExpectedMapping));
            if (any) {
                matches++;
            } else {
                log.info("Could not find corresponding allocation context for AC with ID '" + ac1.getId() + "'.");
            }
        }
        comparisons = expected.getAllocationContexts_Allocation().size() +
            actual.getAllocationContexts_Allocation().size() - matches;
        // check links
        Set < String > usedContainerIds = actual.getAllocationContexts_Allocation().stream()
            .map(ac - > ac.getResourceContainer_AllocationContext().getId()).collect(Collectors.toSet());
        int linkmatches = 0;
        int linkcomparisons = 0;
        for (LinkingResource lr1: actual.getTargetResourceEnvironment_Allocation()
            .getLinkingResources__ResourceEnvironment()) {
            boolean isConsidered = lr1.getConnectedResourceContainers_LinkingResource().stream()
                .allMatch(rc - > usedContainerIds.contains(rc.getId()));
            if (isConsidered) {
                boolean any = expected.getTargetResourceEnvironment_Allocation()
                    .getLinkingResources__ResourceEnvironment().stream()
                    .anyMatch(lr2 - > linkEqual(actualToExpectedMapping, lr1, lr2));
                if (any) {
                    linkmatches++;
                } else {
                    log.info("Could not find corresponding link for link for ID '" + lr1.getId() + "'.");
                }
                linkcomparisons++;
            }
        }
        return (double)(linkmatches + matches) / (double)(linkcomparisons + comparisons);
    }
    private boolean linkEqual(Map < ResourceContainer, ResourceContainer > actualToExpectedMapping, LinkingResource lr1,
        LinkingResource lr2) {
        if (lr1.getConnectedResourceContainers_LinkingResource().size() == lr2
            .getConnectedResourceContainers_LinkingResource().size()) {
            for (ResourceContainer rci: lr1.getConnectedResourceContainers_LinkingResource()) {
                if (!actualToExpectedMapping.containsKey(rci)) {
                    return false;
                }
                String mapped = actualToExpectedMapping.get(rci).getId();
                if (!lr2.getConnectedResourceContainers_LinkingResource().stream().anyMatch(am - > {
                        return am.getId().equals(mapped);
                    })) {
                    return false;
                }
            }
            return true;
        }
        return false;
    }
    private boolean allocationContextEqual(AllocationContext ac1, AllocationContext ac2,
        Map < ResourceContainer, ResourceContainer > actualToExpectedMapping) {
        return ac1.getAssemblyContext_AllocationContext().getEncapsulatedComponent__AssemblyContext().getId()
            .equals(ac2.getAssemblyContext_AllocationContext().getEncapsulatedComponent__AssemblyContext()
        .getId()) &&
            containerEqual(ac1.getResourceContainer_AllocationContext(), ac1.getAllocation_AllocationContext(),
                ac2.getResourceContainer_AllocationContext(), ac2.getAllocation_AllocationContext(),
                actualToExpectedMapping);
    }
    private boolean containerEqual(ResourceContainer container1, Allocation allocation1, ResourceContainer container2,
        Allocation allocation2, Map < ResourceContainer, ResourceContainer > actualToExpectedMapping) {
        if (actualToExpectedMapping.containsKey(container1)) {
            return actualToExpectedMapping.get(container1) == container2;
        } else if (actualToExpectedMapping.containsKey(container2)) {
            return actualToExpectedMapping.get(container2) == container1;
        }
        Map < String, Integer > acMapping1 = new HashMap < > ();
        Map < String, Integer > acMapping2 = new HashMap < > ();
        allocation1.getAllocationContexts_Allocation().stream().forEach(ac - > {
            if (ac.getResourceContainer_AllocationContext().getId().equals(container1.getId())) {
                incrementOrAdd(acMapping1,
                    ac.getAssemblyContext_AllocationContext()
                    .getEncapsulatedComponent__AssemblyContext().getId(),
                    1);
            }
        });
        allocation2.getAllocationContexts_Allocation().stream().forEach(ac - > {
            if (ac.getResourceContainer_AllocationContext().getId().equals(container2.getId())) {
                incrementOrAdd(acMapping2,
                    ac.getAssemblyContext_AllocationContext()
                    .getEncapsulatedComponent__AssemblyContext().getId(),
                    1);
            }
        });
        if (acMapping1.size() == acMapping2.size()) {
            boolean deploymentEqual = acMapping1.entrySet().stream().allMatch(ent - > {
                return ent.getValue() == acMapping2.get(ent.getKey());
            });
            if (deploymentEqual && !actualToExpectedMapping.containsKey(container1)) {
                actualToExpectedMapping.put(container1, container2);
                return true;
            }
        }
        return false;
    }
    private void incrementOrAdd(Map < String, Integer > map, String key, int add) {
        if (map.containsKey(key)) {
            map.put(key, map.get(key) + add);
        } else {
            map.put(key, add);
        }
    }
}
```

The code defines a class named `PCMDeploymentComparator `that contains a public method `compareAllocations `that takes two `Allocation` objects (=Allocation Models) as parameters and returns a double value.

The method calculates the similarity between the two `Allocation `objects using the Jaccard coefficient. The Jaccard coefficient is a measure of similarity between two sets. It is defined as the size of the intersection divided by the size of the union of the sets.

The method first creates a mapping between the `ResourceContainer `objects in the two `Allocation `objects. It then compares each `AllocationContext `object in the first `Allocation `object with each `AllocationContext `object in the second `Allocation `object. If a match is found, it increments the `matches `counter. If a match is not found, it logs a message indicating that a corresponding allocation context could not be found.

The method then calculates the total number of comparisons required by adding the sizes of the two sets of `AllocationContext `objects and subtracting the number of matches.

Next, the method checks the links between the `ResourceContainer `objects in the two `Allocation `objects. It first creates a set of `ResourceContainer` objects that are used in the first `Allocation `object. It then compares each `LinkingResource `object in the first `Allocation `object with each `LinkingResource` object in the second `Allocation `object. If a match is found and all of the `ResourceContainer `objects in the first `LinkingResource `object are used in the first `Allocation `object, it increments the `linkmatches `counter. If a match is not found, it logs a message indicating that a corresponding link could not be found.

Finally, the method returns the Jaccard coefficient calculated from the "matches", "comparisons", "linkmatches", and "linkcomparisons" counters.