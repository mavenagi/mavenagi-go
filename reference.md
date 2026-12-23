# Reference
## Actions
<details><summary><code>client.Actions.Search(request) -> *mavenagigo.ActionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `POST /v1/capabilities/search`, which searches every kind of capability
at once. It returns the fields every capability shares rather than the whole Action;
fetch one by its kind and reference ID for the rest.

Pagination is limited to the first 10,000 matching actions: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ActionsSearchRequest{}
client.Actions.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ActionsSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Actions.CreateOrUpdate(request) -> *mavenagigo.ActionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an action or create it if it doesn't exist

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ActionRequest{
        ActionID: &mavenagigo.EntityIDBase{
            ReferenceID: "get-balance",
        },
        Name: "Get the user's balance",
        Description: "This action calls an API to get the user's current balance.",
        UserInteractionRequired: false,
        UserFormParameters: []*mavenagigo.ActionParameter{},
        Precondition: &mavenagigo.Precondition{
            Group: &mavenagigo.PreconditionGroup{
                Operator: mavenagigo.PreconditionGroupOperatorAnd,
                Preconditions: []*mavenagigo.Precondition{
                    &mavenagigo.Precondition{
                        User: &mavenagigo.MetadataPrecondition{
                            Key: "userKey",
                        },
                    },
                    &mavenagigo.Precondition{
                        User: &mavenagigo.MetadataPrecondition{
                            Key: "userKey2",
                        },
                    },
                },
            },
        },
        Language: mavenagigo.String(
            "en",
        ),
    }
client.Actions.CreateOrUpdate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ActionRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Actions.Get(ActionReferenceID) -> *mavenagigo.ActionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `GET /v1/capabilities/ACTION/{referenceId}`, which returns this same
object for an action and the equivalent for every other kind of capability.

Get an action by its supplied ID

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ActionGetRequest{}
client.Actions.Get(
        context.TODO(),
        "get-balance",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**actionReferenceID:** `string` — The reference ID of the action to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the action to get. If not provided the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Actions.Patch(ActionReferenceID, request) -> *mavenagigo.ActionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable action fields

The `appId` field can be provided to update an action owned by a different app.
All other fields will overwrite the existing value on the action only if provided.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ActionPatchRequest{
        Instructions: mavenagigo.String(
            "Use this action when the user asks about their account balance or remaining credits.",
        ),
        LlmInclusionStatus: mavenagigo.LlmInclusionStatusWhenRelevant.Ptr(),
        SegmentID: &mavenagigo.EntityID{
            ReferenceID: "premium-users",
            AppID: "my-billing-system",
            OrganizationID: "acme",
            AgentID: "support",
            Type: mavenagigo.EntityTypeSegment,
        },
    }
client.Actions.Patch(
        context.TODO(),
        "get-balance",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**actionReferenceID:** `string` — The reference ID of the action to patch.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the action to patch. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**userInteractionRequired:** `*bool` 

Whether the action requires user interaction to execute. An action with a `FILE`
parameter must require it. Only an action bound to a Function, after this request,
takes it; for any other action the request fails with a 400, because the app that
registered the action sets this value again on every install and update.
    
</dd>
</dl>

<dl>
<dd>

**instructions:** `*string` — The instructions given to the LLM when determining whether to execute the action. At most 4,096 characters.
    
</dd>
</dl>

<dl>
<dd>

**llmInclusionStatus:** `*mavenagigo.LlmInclusionStatus` 

Determines whether the action is sent to the LLM as part of a conversation.

For agents using charters, `ALWAYS` and `WHEN_RELEVANT` do the same thing: the action is available when a matched charter references it. `NEVER` still makes it unavailable.
    
</dd>
</dl>

<dl>
<dd>

**segmentID:** `*mavenagigo.EntityID` 

Deprecated. Superseded by charters, which determine when knowledge bases and actions apply. Has no effect for agents using charters.

The ID of the segment that must be matched for the action to be relevant to a conversation.
A null value will remove the segment from the action, it will be available on all conversations.
    
</dd>
</dl>

<dl>
<dd>

**sideEffects:** `*mavenagigo.SideEffects` 

Whether executing this action causes side effects.
A null value clears it back to undeclared.
    
</dd>
</dl>

<dl>
<dd>

**functionBinding:** `*mavenagigo.FunctionVersionBinding` 

The Function version to bind this action to. A null value unbinds it, so the app's
own handler runs it again.

Bind a Function only to a action that your own app created, for example through Agent
Designer or the Maven MCP server. An installed app registers its actions again on every
install and update, which replaces what it set, so a action it owns can stop matching the
Function. To run new code in place of such a action, create a new action owned by your app
and bind that. The Function itself can belong to any app.

Binding doesn't make the agent use the action. In an agent whose `migrations.charterMode`
is true, the default for agents created through `agents.create`, it runs only once a live
Charter lists it in `references.actionIds`, like any action.
    
</dd>
</dl>

<dl>
<dd>

**userFormParameters:** `[]*mavenagigo.ActionParameter` 

The parameters the action collects. A bound action's parameters must match its
Function version's exactly, so moving to a version that declares different
parameters sends them with `functionBinding` in the same request.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Actions.Delete(ActionReferenceID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `DELETE /v1/capabilities/ACTION/{referenceId}`, which deletes any kind of
capability the same way.

Delete an action

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Actions.Delete(
        context.TODO(),
        "get-balance",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**actionReferenceID:** `string` — The reference ID of the action to unregister. All other entity ID fields are inferred from the request.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AgentVariants
<details><summary><code>client.AgentVariants.CreateOrUpdate(request) -> *mavenagigo.AgentVariantResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new agent variant, optionally based on an existing variant, or updates it if it already exists.

Fork one working variant for each change. Before you fork, search for a variant with no traffic that already holds the change, and stage edits there.

If a baseVariantId is provided, the new variant is forked from the specified base variant: it shares the base's configuration and starts with an empty working set. A variant's base is fixed when it is created: an update must pass the same baseVariantId (or omit it, if the variant has no base), and is otherwise rejected.

Updating an existing agent variant sets its title and description, clearing the description if the request omits it, and leaves its status unchanged. Updating a deleted one resurrects it in place as an ACTIVE variant, keeping its original ID, creation metadata, and configuration. Creating or resurrecting a variant needs an ACTIVE base (reason `VARIANT_NOT_ACTIVE` otherwise), so resurrect a deleted base variant before its children. Updating an existing variant doesn't, so a retried create still succeeds after its base is archived.

Creating or resurrecting a variant is rejected with reason `VARIANT_LIMIT_REACHED` while the agent is at its limit of ACTIVE variants (25 by default; the error message gives the agent's limit). Archived and deleted variants don't count, so archive one to make room. Updating an existing ACTIVE variant isn't limited.

The response includes the details of the created or updated agent variant.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AgentVariantRequest{
        BaseVariantID: &mavenagigo.EntityIDWithoutAgent{
            ReferenceID: "variant_456",
            AppID: "zendesk",
            Type: mavenagigo.EntityTypeAgentVariant,
        },
        VariantID: &mavenagigo.EntityIDBase{
            ReferenceID: "variant_789",
        },
        Title: "Support agent Working 2",
        Description: mavenagigo.String(
            "",
        ),
    }
client.AgentVariants.CreateOrUpdate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.AgentVariantRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.List(request) -> *mavenagigo.ListAgentVariantsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all agent variants for an agent

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AgentVariantListRequest{
        Page: mavenagigo.Int(
            0,
        ),
        Size: mavenagigo.Int(
            20,
        ),
        SortDesc: mavenagigo.Bool(
            true,
        ),
    }
client.AgentVariants.List(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.AgentVariantListRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.Search(request) -> *mavenagigo.AgentVariantsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search an agent's variants, most recently updated first by default. A variant must match every filter given; omitting `filter` returns every ACTIVE variant.

Each result carries the variant's traffic in the agent's latest traffic configuration revision and the number of edits staged in its working set.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AgentVariantsSearchRequest{
        Filter: &mavenagigo.AgentVariantFilter{
            Live: mavenagigo.Bool(
                true,
            ),
        },
    }
client.AgentVariants.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.AgentVariantsSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.Get(VariantReferenceID) -> *mavenagigo.AgentVariantResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the details of a specific agent variant by its ID

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AgentVariantBaseGetRequest{}
client.AgentVariants.Get(
        context.TODO(),
        "variantReferenceId_123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variantReferenceID:** `string` — The referenceId of the agent variant to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the agent variant to get. If not provided the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.Patch(VariantReferenceID, request) -> *mavenagigo.AgentVariantResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a specific agent variant's metadata, such as description or status. The request body can include any of the updatable fields.

A deleted variant can't be patched (reason `VARIANT_NOT_ACTIVE`). Bring it back with createOrUpdate instead, which resurrects it (its base, if it has one, must be ACTIVE).

Setting an archived variant's status back to ACTIVE is rejected with reason `VARIANT_LIMIT_REACHED` while the agent is at its limit of ACTIVE variants.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.PatchAgentVariantRequest{}
client.AgentVariants.Patch(
        context.TODO(),
        "variantReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variantReferenceID:** `string` — The referenceId of the agent variant to patch.
    
</dd>
</dl>

<dl>
<dd>

**title:** `*string` — A new title for the agent variant. Omit to leave it unchanged. It can't be blank, and it can't be removed.
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — An optional description for the agent variant. Can be set to null to remove.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*mavenagigo.AgentVariantStatus` — The new status of the agent variant, ACTIVE or INACTIVE. INACTIVE archives the variant ("Archived" in Agent Designer), and ACTIVE unarchives it. A variant with live traffic can't be archived (reason `CANNOT_ARCHIVE_LIVE_VARIANT`), so move its traffic first. DELETED is rejected; use delete instead.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the agent variant field to patch. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.UpdateTrafficConfig(request) -> *mavenagigo.TrafficConfigResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds a new traffic configuration revision for the agent in the request context. Traffic
configuration is agent-wide: each rule names the variant it routes to, and the rules
together define how the agent's live traffic is split across its variants.

Revisions are never overwritten in place: each call inserts a new revision as the successor to the agent's current one. `expectedRevisionSequence` is required once a revision already exists and acts as a compare-and-swap guard -- it must match the agent's current revision sequence or the call is rejected, ensuring only one caller's update is accepted as the successor to the revision it actually observed.

Every rule's variant must be ACTIVE and have no staged edits in its working set (`VARIANT_HAS_STAGED_EDITS`), even at 0%. The rules must route all of the agent's traffic: their percentages sum to 100, so an empty list is rejected. A revision holds only the split; there is no production or default variant, and a read or write that names no variant is rejected while its entity type is versioned (`VARIANT_REQUIRED`).

Traffic can be changed only while at least one entity type is versioned for the agent (see the agent's `migrations.versionedEntityTypes`). Otherwise the call is rejected with 501.

Shown in Agent Designer as "Traffic Control".

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.UpdateTrafficConfigRequest{
        Rules: []*mavenagigo.TrafficRule{
            &mavenagigo.TrafficRule{
                VariantID: &mavenagigo.EntityID{
                    OrganizationID: "organizationId",
                    AgentID: "agentId",
                    Type: mavenagigo.EntityTypeAgent,
                    AppID: "appId",
                    ReferenceID: "x",
                },
                Percentage: 1.1,
                Condition: "condition",
            },
            &mavenagigo.TrafficRule{
                VariantID: &mavenagigo.EntityID{
                    OrganizationID: "organizationId",
                    AgentID: "agentId",
                    Type: mavenagigo.EntityTypeAgent,
                    AppID: "appId",
                    ReferenceID: "x",
                },
                Percentage: 1.1,
                Condition: "condition",
            },
        },
    }
client.AgentVariants.UpdateTrafficConfig(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.UpdateTrafficConfigRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.GetTrafficConfig(TrafficConfigReferenceID) -> *mavenagigo.TrafficConfigResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a specific traffic configuration revision of the agent in the request context.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.GetTrafficConfigRequest{}
client.AgentVariants.GetTrafficConfig(
        context.TODO(),
        "trafficConfigReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**trafficConfigReferenceID:** `string` — The unique identifier of the traffic configuration to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**trafficConfigAppID:** `*string` — The App ID of the traffic configuration to retrieve. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.GetActiveTrafficConfig() -> *mavenagigo.TrafficConfigResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the traffic configuration currently routing live traffic for the agent in the request context.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.AgentVariants.GetActiveTrafficConfig(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.ListTrafficConfigs() -> *mavenagigo.ListTrafficConfigsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the traffic configuration revisions of the agent in the request context, newest first by default.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ListTrafficConfigsRequest{}
client.AgentVariants.ListTrafficConfigs(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `*int` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `*int` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sortDesc:** `*bool` — Whether to sort descending (newest revision first), defaults to true
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.ListEdits(VariantReferenceID, request) -> *mavenagigo.WorkingSetEditsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all working set edits associated with a specific agent variant. Intelligent field and charter edits are paged in `data`; the versioned agent settings staged are in `agentSettingEdits`, outside the page.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.WorkingSetEditsRequest{}
client.AgentVariants.ListEdits(
        context.TODO(),
        "variantReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variantReferenceID:** `string` — The referenceId of the agent variant to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.WorkingSetEditsRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.GetEntityEdit(VariantReferenceID, request) -> *mavenagigo.EntityEditResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the edit staged for one entity in an agent variant's working set. A 404 means nothing is staged for it. `entityId.type` must be `INTELLIGENT_FIELD` or `CHARTER`; any other type is rejected with a 400. A versioned agent setting's staged edit is read with `getSettingEdit`.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.GetEntityEditByIDRequest{
        EntityID: &mavenagigo.EntityIDWithoutAgent{
            Type: mavenagigo.EntityTypeAgent,
            AppID: "appId",
            ReferenceID: "x",
        },
    }
client.AgentVariants.GetEntityEdit(
        context.TODO(),
        "variantReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variantReferenceID:** `string` — The referenceId of the agent variant.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the agent variant. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**entityID:** `*mavenagigo.EntityIDWithoutAgent` — The entity whose staged edit to get.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.GetSettingEdit(VariantReferenceID, request) -> *mavenagigo.AgentSettingEdits</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the edit staged for one versioned agent setting in an agent variant's working set, the `getEntityEdit` counterpart for settings. A 404 means nothing is staged for it.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.GetSettingEditRequest{
        Setting: mavenagigo.AgentSettingNameSystemFallbackMessage,
    }
client.AgentVariants.GetSettingEdit(
        context.TODO(),
        "variantReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variantReferenceID:** `string` — The referenceId of the agent variant.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the agent variant. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**setting:** `*mavenagigo.AgentSettingName` — The setting whose staged edit to get.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.DiffWorkingSet(VariantReferenceID, request) -> *mavenagigo.WorkingSetDiffResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Shows what committing an agent variant's working set would change. For each intelligent field that would change, returns one `IntelligentFieldDiff`, and for each charter one `CharterDiff`: `before` is it as the variant's snapshot has it, and `after` is it once the staged edits are applied. Each list is ordered as `compare` orders it. `agentSettings` holds the versioned agent settings the same way, and is absent when the working set changes none.

A field or charter the working set deletes is `deleted`. One created and deleted within the same working set doesn't appear.

To read one entity's staged edit, use `getEntityEdit`, or `getSettingEdit` for a versioned agent setting.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.WorkingSetDiffRequest{}
client.AgentVariants.DiffWorkingSet(
        context.TODO(),
        "variantReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variantReferenceID:** `string` — The referenceId of the agent variant whose working set to diff.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the agent variant. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.DiscardEdits(VariantReferenceID) -> *mavenagigo.AgentVariantResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Discards every edit staged in an agent variant's working set, returning the variant to its
committed configuration. Unrecoverable: the discarded edits are gone.

Succeeds with the variant unchanged when the working set is already empty. Published
versions of the affected entities are untouched -- only the staged edits are removed.

Pass `expectedWorkingSetRevision` to discard only what you last read: if an edit was staged
since, the request fails with reason `STALE_WORKING_SET` and nothing is discarded. An
empty working set succeeds whatever revision is passed, so resending a discard is safe.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.DiscardWorkingSetEditsRequest{}
client.AgentVariants.DiscardEdits(
        context.TODO(),
        "variantReferenceId_123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variantReferenceID:** `string` — The referenceId of the agent variant whose working set should be discarded.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the agent variant to discard edits for. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**expectedWorkingSetRevision:** `*int64` — The variant's `workingSetRevision` as last read. If given and the working set has changed since, the request is rejected with reason `STALE_WORKING_SET`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.Delete(VariantReferenceID) -> *mavenagigo.AgentVariantResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an agent variant, and every variant forked from it. A deleted variant is marked DELETED, not erased: `createOrUpdate` with the same ID resurrects it with its configuration. Rejected while the variant has live traffic (reason `CANNOT_ARCHIVE_LIVE_VARIANT`) or while any variant forked from it is ACTIVE.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AgentVariantDeleteRequest{}
client.AgentVariants.Delete(
        context.TODO(),
        "variantReferenceId_123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variantReferenceID:** `string` — The referenceId of the agent variant to delete.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the agent variant field to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.Commit(VariantReferenceID, request) -> *mavenagigo.AgentVariantResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Commits the source variant's staged edits: creates a new agent variant, named by `newVariantId`, whose configuration is the source's plus the edits staged in its working set. The source keeps its own configuration. The response describes the new variant.

The new variant's base is the source's base, even if that base has since been archived, so it takes the source's place next to the same variants. Its `committedFromVariantId` names the source. It's created in the calling app. By default the source's working set is cleared; pass `clearWorkingSet: false` to keep it.

Pass `archiveSource: true` to replace the source: the source is archived in the same transaction that creates the new variant, so either both happen or neither does. The source then no longer counts toward the agent's limit of ACTIVE variants, so a replace succeeds at the limit.

To test staged edits, commit with `archiveSource: true` and test the new variant. It has no traffic, so you can stage fixes on it and commit again. Each round then replaces the variant instead of adding one.

Mint a new `newVariantId` for each commit. A request naming a variant that already exists, deleted ones included, is rejected, so a resend after a lost response fails with `VARIANT_ALREADY_EXISTS`: read the variant by `newVariantId` to see what the first attempt committed.

Rejections:
- `VARIANT_NOT_ACTIVE`: the source is archived or deleted.
- `STALE_WORKING_SET`: `expectedWorkingSetRevision` isn't the source's current `workingSetRevision`. Re-read the working set and retry.
- `WORKING_SET_HAS_UNVERSIONED_EDITS`: the working set holds edits of an entity type or agent setting that isn't versioned for the agent now. This can only happen after Maven turns versioning off for the agent; contact Maven support.
- `NOTHING_TO_COMMIT`: the staged edits don't change the source's configuration.
- `VARIANT_ALREADY_EXISTS`: a variant named `newVariantId` already exists.
- `CANNOT_ARCHIVE_LIVE_VARIANT`: `archiveSource` is true and the source has live traffic, so it can't be archived. Move its traffic elsewhere, or commit without `archiveSource`.
- `VARIANT_LIMIT_REACHED`: the agent is at its limit of ACTIVE variants (25 by default; the error message gives the agent's limit), and the new variant would exceed it. A commit with `archiveSource: true` doesn't add one, so it isn't refused at the limit. Otherwise, archive or delete a variant, then retry.

`archiveSource: true` can't be combined with `clearWorkingSet: false` (a 400 with no reason), since the kept edits would be left on an archived variant.

Shown in Agent Designer as "Publish".

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AgentVariantCommitRequest{
        NewVariantID: &mavenagigo.EntityIDBase{
            ReferenceID: "x",
        },
        ExpectedWorkingSetRevision: 1000000,
        Title: "title",
    }
client.AgentVariants.Commit(
        context.TODO(),
        "variantReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variantReferenceID:** `string` — The referenceId of the agent variant whose staged edits to commit.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the agent variant to commit. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**newVariantID:** `*mavenagigo.EntityIDBase` — The reference ID for the new variant, minted by the caller. Must not name an existing variant. Up to 64 characters of a-z, A-Z, 0-9, underscores and dashes, as for createOrUpdate.
    
</dd>
</dl>

<dl>
<dd>

**expectedWorkingSetRevision:** `int64` — The source's `workingSetRevision` as last read, from the variant or its working set. If edits were staged since, the request is rejected with reason `STALE_WORKING_SET`. Must be at least 1, since staging an edit advances the revision.
    
</dd>
</dl>

<dl>
<dd>

**title:** `string` — The new variant's title. Must not be blank.
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — The new variant's description, e.g. release notes. Omit for none.
    
</dd>
</dl>

<dl>
<dd>

**clearWorkingSet:** `*bool` — Whether to clear the source's working set. Defaults to true. Set false to commit a clean copy, e.g. for a simulator, while the user keeps editing the source. This adds a variant, so archive the copy when its test is complete.
    
</dd>
</dl>

<dl>
<dd>

**archiveSource:** `*bool` — Whether to archive the source in the same transaction, so the new variant replaces it. Defaults to false. Rejected with reason `CANNOT_ARCHIVE_LIVE_VARIANT` if the source has live traffic. Can't be combined with `clearWorkingSet: false` (a 400), since the kept edits would be left on an archived variant.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AgentVariants.Compare(request) -> *mavenagigo.AgentVariantCompareResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Compares the intelligent fields, charters and versioned agent settings in two variants' snapshots: what changed going from `fromVariantId`, the baseline, to `toVariantId`, as `git diff <from> <to>` reads. So comparing from a variant's `baseVariantId` to the variant shows what the variant changed. Staged edits aren't included; diff those with `diffWorkingSet`.

Each field that differs is one `IntelligentFieldDiff`, and each charter one `CharterDiff`, oldest change first: `before` is it as `fromVariantId` has it and `after` as `toVariantId` has it. `agentSettings` holds every versioned agent setting on each side when any differs, and is absent when none does. A field or charter at a DELETED version counts as absent, so one deleted in `toVariantId` is `deleted`.

`entityId` narrows the differences to one intelligent field or charter, and `setting` to one versioned agent setting; naming both is rejected with a 400.

Either variant can be archived or deleted. Comparing a variant with itself returns no differences.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AgentVariantCompareRequest{
        FromVariantID: &mavenagigo.EntityIDWithoutAgent{
            ReferenceID: "variant_123",
            AppID: "zendesk",
            Type: mavenagigo.EntityTypeAgentVariant,
        },
        ToVariantID: &mavenagigo.EntityIDWithoutAgent{
            ReferenceID: "variant_456",
            AppID: "zendesk",
            Type: mavenagigo.EntityTypeAgentVariant,
        },
    }
client.AgentVariants.Compare(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.AgentVariantCompareRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Agents
<details><summary><code>client.Agents.Search(request) -> *mavenagigo.AgentsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for agents across all organizations.

Only Maven staff hold this permission.

<Note>**Required permission:** `read:all-organizations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AgentsSearchRequest{}
client.Agents.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.AgentsSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Agents.List(OrganizationReferenceID) -> []*mavenagigo.Agent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists all agents for an organization

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Agents.List(
        context.TODO(),
        "organizationReferenceId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationReferenceID:** `string` — The ID of the organization.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Agents.Create(OrganizationReferenceID, AgentReferenceID, request) -> *mavenagigo.Agent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new agent

<Note>**Required permission:** `create:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CreateAgentRequest{
        Name: "name",
        Environment: mavenagigo.AgentEnvironmentDemo,
    }
client.Agents.Create(
        context.TODO(),
        "organizationReferenceId",
        "agentReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationReferenceID:** `string` — The ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**agentReferenceID:** `string` — The ID of the agent.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.CreateAgentRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Agents.Get(OrganizationReferenceID, AgentReferenceID) -> *mavenagigo.Agent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an agent

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Agents.Get(
        context.TODO(),
        "organizationReferenceId",
        "agentReferenceId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationReferenceID:** `string` — The ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**agentReferenceID:** `string` — The ID of the agent.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Agents.Patch(OrganizationReferenceID, AgentReferenceID, request) -> *mavenagigo.Agent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable agent fields 
All fields will overwrite the existing value on the agent only if provided.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AgentPatchRequest{}
client.Agents.Patch(
        context.TODO(),
        "organizationReferenceId",
        "agentReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationReferenceID:** `string` — The ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**agentReferenceID:** `string` — The ID of the agent.
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — The name of the agent.
    
</dd>
</dl>

<dl>
<dd>

**environment:** `*mavenagigo.AgentEnvironment` — The environment of the agent.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*mavenagigo.AgentStatus` 

Archive the agent with `INACTIVE`, or bring an archived agent back with `ACTIVE`. See `Agent.status`.
While the agent is archived, its scheduled triggers don't run. Unarchiving starts each one again from its next scheduled time; a run missed while archived is skipped.
A patch that unarchives the agent can change other fields too.
    
</dd>
</dl>

<dl>
<dd>

**defaultTimezone:** `*string` — The agent's default timezone. This is used when a timezone is not set on a conversation.
    
</dd>
</dl>

<dl>
<dd>

**enabledPiiCategories:** `[]*mavenagigo.PiiCategory` 

The PII categories that are enabled for the agent. The set replaces the agent's
current categories: to add one, read the agent and send its current set plus the new one.
    
</dd>
</dl>

<dl>
<dd>

**migrations:** `*mavenagigo.AgentMigrationsPatch` — Changes to where the agent stands in Maven's platform migrations. See `Agent.migrations`.
    
</dd>
</dl>

<dl>
<dd>

**systemFallbackMessage:** `*string` 

The system fallback message.

Rejected with reason `VARIANT_REQUIRED` while `SYSTEM_FALLBACK_MESSAGE` is in the agent's `migrations.versionedEntityTypes`; set it in an agent variant through `patchVersionedSettings`.
    
</dd>
</dl>

<dl>
<dd>

**persona:** `*mavenagigo.LlmPersona` — Deprecated. Superseded by charters, which determine agent behavior per round. Has no effect for agents using charters.
    
</dd>
</dl>

<dl>
<dd>

**additionalPromptText:** `*string` — Deprecated. Superseded by charters, which determine agent behavior per round. Has no effect for agents using charters.
    
</dd>
</dl>

<dl>
<dd>

**categoryGenerationPromptText:** `*string` 

Deprecated. Use `categoryIntelligentFieldId` instead. Not supported on new agents, and ignored while `categoryIntelligentFieldId` is set.

LLM prompt for category generation.
    
</dd>
</dl>

<dl>
<dd>

**categoryIntelligentFieldID:** `*mavenagigo.EntityIDWithoutAgent` 

The intelligent field whose value becomes each conversation's category. Send null to clear it.

Must be a `STRING` conversation field on this agent. Giving the field `enumOptions` is highly recommended, so the category comes from a fixed list.

The field must be `ACTIVE` to produce values. While it is inactive, conversations get no category. With agent variants, a conversation gets a category only if the field is active in its variant. Categories are capped at 280 characters.
    
</dd>
</dl>

<dl>
<dd>

**contentSafetyViolationResponsePromptText:** `*string` 

Instructions to an LLM that writes the reply when the user's message is blocked for harmful content (hate, self-harm, sexual or violence). The LLM sees only these instructions and the blocked message, not the agent's charters, knowledge or earlier messages. To send fixed wording, say so in the instructions, for example `Always reply with exactly: "…"`.

A message flagged as a prompt attack always gets the default reply, even when it was also flagged for harmful content. So does every blocked message while this is not set.

Rejected with reason `VARIANT_REQUIRED` while `CONTENT_SAFETY_VIOLATION_RESPONSE_PROMPT_TEXT` is in the agent's `migrations.versionedEntityTypes`; set it in an agent variant through `patchVersionedSettings`.
    
</dd>
</dl>

<dl>
<dd>

**voice:** `*mavenagigo.VoiceSettingsPatch` — Changes to how the agent sounds on voice calls. See `Agent.voice`.
    
</dd>
</dl>

<dl>
<dd>

**rejectQuestionsWithoutKnowledge:** `*bool` 

Deprecated. Superseded by charters, which determine agent behavior per round. Has no effect for agents using charters.

Return the system fallback message on all questions that have no relevant knowledge bases or actions.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Agents.Delete(OrganizationReferenceID, AgentReferenceID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an agent.

<Note>**Required permission:** `delete:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Agents.Delete(
        context.TODO(),
        "organizationReferenceId",
        "agentReferenceId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationReferenceID:** `string` — The ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**agentReferenceID:** `string` — The ID of the agent.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Agents.GetVersionedSettings(OrganizationReferenceID, AgentReferenceID) -> *mavenagigo.VersionedAgentSettings</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the agent's system fallback message and content-safety reply instructions.

Maven can turn on versioning for either setting. A versioned setting is listed in the
agent's `migrations.versionedEntityTypes`, and its changes go through agent variants
instead of applying to the agent directly.

- If either setting is versioned, name a variant. Each versioned setting comes back as
  that variant has it: its staged edit if there is one, otherwise what was last
  published; a setting that isn't versioned comes back as the agent has it. Without a
  variant, the request is rejected with reason `VARIANT_REQUIRED`.
- If neither setting is versioned, don't name a variant. Both come back as the agent has
  them. Naming a variant is a 400.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.GetVersionedAgentSettingsRequest{}
client.Agents.GetVersionedSettings(
        context.TODO(),
        "organizationReferenceId",
        "agentReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationReferenceID:** `string` — The ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**agentReferenceID:** `string` — The ID of the agent.
    
</dd>
</dl>

<dl>
<dd>

**variantReferenceID:** `*string` — The agent variant to read the settings through, by reference ID.
    
</dd>
</dl>

<dl>
<dd>

**variantAppID:** `*string` — The App ID of the agent variant reference. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Agents.PatchVersionedSettings(OrganizationReferenceID, AgentReferenceID, request) -> *mavenagigo.VersionedAgentSettings</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the agent's system fallback message and content-safety reply instructions. Only the
fields you send change; send null to clear one.

- A versioned setting (listed in `migrations.versionedEntityTypes`) is staged in the
  variant you name, and goes live when that variant is published.
- A setting that isn't versioned is updated on the agent right away.

Name a variant if any setting you send is versioned (or, when you send none, if either
is versioned), and don't name one otherwise, as for `getVersionedSettings`.

Returns what `getVersionedSettings` returns for the same variant. Without a variant,
versioned settings are left out of the response.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.VersionedAgentSettingsPatchRequest{}
client.Agents.PatchVersionedSettings(
        context.TODO(),
        "organizationReferenceId",
        "agentReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationReferenceID:** `string` — The ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**agentReferenceID:** `string` — The ID of the agent.
    
</dd>
</dl>

<dl>
<dd>

**variantID:** `*mavenagigo.EntityIDWithoutAgent` — The agent variant to stage the settings in.
    
</dd>
</dl>

<dl>
<dd>

**systemFallbackMessage:** `*string` — Text shown to end users when the system encounters an error while generating a bot response message.
    
</dd>
</dl>

<dl>
<dd>

**contentSafetyViolationResponsePromptText:** `*string` 

Instructions to an LLM that writes the reply when the user's message is blocked for harmful content (hate, self-harm, sexual or violence). The LLM sees only these instructions and the blocked message, not the agent's charters, knowledge or earlier messages. To send fixed wording, say so in the instructions, for example `Always reply with exactly: "…"`.

A message flagged as a prompt attack always gets the default reply, even when it was also flagged for harmful content. So does every blocked message while this is not set.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Analytics
<details><summary><code>client.Analytics.GetConversationTable(request) -> *mavenagigo.ConversationTableResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves structured conversation data formatted as a table, allowing users to group, filter, and define specific metrics to display as columns.

To count conversations, leave `fieldGroupings` empty and add one `count` column. The result
is a single row. Like search, the filter leaves out simulations and conversations that are
not eligible for billing. To count every conversation, set `conversationFilter.simulationFilter`
to `ALL` and list all three `billable` values.

<Note>**Required permission:** `read:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ConversationTableRequest{
        ConversationFilter: &mavenagigo.ConversationFilter{
            Languages: []string{
                "en",
                "es",
            },
        },
        TimeGrouping: mavenagigo.TimeIntervalDay.Ptr(),
        FieldGroupings: []*mavenagigo.ConversationGroupBy{
            &mavenagigo.ConversationGroupBy{
                Field: mavenagigo.ConversationFieldCategory,
            },
        },
        ColumnDefinitions: []*mavenagigo.ConversationColumnDefinition{
            &mavenagigo.ConversationColumnDefinition{
                Header: "count",
                Metric: &mavenagigo.ConversationMetric{
                    Count: &mavenagigo.ConversationCount{},
                },
            },
            &mavenagigo.ConversationColumnDefinition{
                Header: "avg_first_response_time",
                Metric: &mavenagigo.ConversationMetric{
                    Average: &mavenagigo.ConversationAverage{
                        TargetField: mavenagigo.NumericConversationFieldFirstResponseTime,
                    },
                },
            },
            &mavenagigo.ConversationColumnDefinition{
                Header: "percentile_handle_time",
                Metric: &mavenagigo.ConversationMetric{
                    Percentile: &mavenagigo.ConversationPercentile{
                        TargetField: mavenagigo.NumericConversationFieldHandleTime,
                        Percentile: 25,
                    },
                },
            },
        },
    }
client.Analytics.GetConversationTable(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ConversationTableRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Analytics.GetConversationChart(request) -> *mavenagigo.ChartResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches conversation data visualized in a chart format. Supported chart types include pie chart, date histogram, and stacked bar charts.

<Note>**Required permission:** `read:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ConversationChartRequest{
        PieChart: &mavenagigo.ConversationPieChartRequest{
            ConversationFilter: &mavenagigo.ConversationFilter{
                Languages: []string{
                    "en",
                    "es",
                },
            },
            GroupBy: &mavenagigo.ConversationGroupBy{
                Field: mavenagigo.ConversationFieldCategory,
            },
            Metric: &mavenagigo.ConversationMetric{
                Count: &mavenagigo.ConversationCount{},
            },
        },
    }
client.Analytics.GetConversationChart(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ConversationChartRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Analytics.ExportConversationTable(request) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Export the conversation analytics table to a CSV file.

This outputs the current table view defined by the request. For most programmatic use cases, prefer `getConversationTable` and format client-side. The CSV format may change and should not be relied upon by code consumers.

<Note>**Required permission:** `read:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ConversationTableRequest{
        FieldGroupings: []*mavenagigo.ConversationGroupBy{
            &mavenagigo.ConversationGroupBy{
                Field: mavenagigo.ConversationFieldCategory,
            },
            &mavenagigo.ConversationGroupBy{
                Field: mavenagigo.ConversationFieldCategory,
            },
        },
        ColumnDefinitions: []*mavenagigo.ConversationColumnDefinition{
            &mavenagigo.ConversationColumnDefinition{
                Metric: &mavenagigo.ConversationMetric{
                    Count: &mavenagigo.ConversationCount{},
                },
                Header: "header",
            },
            &mavenagigo.ConversationColumnDefinition{
                Metric: &mavenagigo.ConversationMetric{
                    Count: &mavenagigo.ConversationCount{},
                },
                Header: "header",
            },
        },
    }
client.Analytics.ExportConversationTable(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ConversationTableRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Analytics.GetAgentUserTable(request) -> *mavenagigo.AgentUserTableResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves structured agent user data formatted as a table, allowing users to group, filter,  and define specific metrics to display as columns.
<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AgentUserTableRequest{
        AgentUserFilter: &mavenagigo.AgentUserFilter{
            Search: mavenagigo.String(
                "john",
            ),
        },
        ColumnDefinitions: []*mavenagigo.AgentUserColumnDefinition{
            &mavenagigo.AgentUserColumnDefinition{
                Header: "user_count",
                Metric: &mavenagigo.AgentUserMetric{
                    Count: &mavenagigo.AgentUserCount{},
                },
            },
        },
    }
client.Analytics.GetAgentUserTable(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.AgentUserTableRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Analytics.GetEventTable(request) -> *mavenagigo.EventTableResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves structured event data formatted as a table, allowing users to group, filter,  and define specific metrics to display as columns.
<Note>**Required permission:** `read:events`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.EventTableRequest{
        EventFilter: &mavenagigo.EventFilter{
            EventTypes: []mavenagigo.EventType{
                mavenagigo.EventTypeUser,
            },
        },
        FieldGroupings: []*mavenagigo.EventGroupBy{
            &mavenagigo.EventGroupBy{
                Field: mavenagigo.EventFieldEventName,
            },
        },
        ColumnDefinitions: []*mavenagigo.EventColumnDefinition{
            &mavenagigo.EventColumnDefinition{
                Header: "event_count",
                Metric: &mavenagigo.EventMetric{
                    Count: &mavenagigo.EventCount{},
                },
            },
        },
    }
client.Analytics.GetEventTable(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.EventTableRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Analytics.GetEventChart(request) -> *mavenagigo.ChartResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches event data visualized in a chart format. Supported chart types include pie chart, date histogram, and stacked bar charts.

<Note>**Required permission:** `read:events`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.EventChartRequest{
        PieChart: &mavenagigo.EventPieChartRequest{
            EventFilter: &mavenagigo.EventFilter{
                EventTypes: []mavenagigo.EventType{
                    mavenagigo.EventTypeUser,
                },
            },
            GroupBy: &mavenagigo.EventGroupBy{
                Field: mavenagigo.EventFieldEventName,
            },
            Metric: &mavenagigo.EventMetric{
                Count: &mavenagigo.EventCount{},
            },
        },
    }
client.Analytics.GetEventChart(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.EventChartRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AppDirectory
<details><summary><code>client.AppDirectory.Search(request) -> *mavenagigo.AppsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists apps available to install on the agent, with filtering and pagination. Each result is a
summary: `get` returns the app's full description, settings schema and instructions.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.DirectoryAppsSearchRequest{}
client.AppDirectory.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.DirectoryAppsSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AppDirectory.SearchFunctions(request) -> *mavenagigo.DirectoryFunctionsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Searches the Functions of the apps that `search` shows to the agent. Use it to find a
Function to bind an action to.

Each result is a Function that has a published version, in an ACTIVE state, in an app that
is not archived. Drafts, deleted Functions and INACTIVE Functions are not returned. Results
are newest first by default.

Only a Function whose `functionType` is `ACTION` can run an action. To return only those,
set `filter.functionTypes` to `[ACTION]`.

To bind an action to a result, the Function's app must be installed on the agent. If
`installed` is `NOT_INSTALLED`, install the app with `install` first. Then create an action
with `functionBinding.functionId` set to the result's `functionId` and
`functionBinding.versionId` set to its `publishedVersionId`. The action's parameters must
match the version's: read them, and the code, with `getFunction`.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.DirectoryFunctionsSearchRequest{}
client.AppDirectory.SearchFunctions(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.DirectoryFunctionsSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AppDirectory.GetFunction(AppID, FunctionReferenceID) -> *mavenagigo.DirectoryFunction</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a Function of an app that `search` shows to the agent, with its published version, that
version's parameters and code included. Returns 404 for a Function that `searchFunctions`
does not return. Older versions and drafts are not returned.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.AppDirectory.GetFunction(
        context.TODO(),
        "appId",
        "functionReferenceId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appID:** `string` — The app that owns the Function (`functionId.appId`).
    
</dd>
</dl>

<dl>
<dd>

**functionReferenceID:** `string` — The Function's reference ID (`functionId.referenceId`).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AppDirectory.Get(AppID) -> *mavenagigo.MarketplaceAppDetail</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets an app and its installation status for the agent.

Before installing, read `installationInstructions` for what to gather and set up first, and
`settingsSchema` for the settings `install` takes.

`settings` returns each `HIDDEN` or `PARTIALLY_VISIBLE` entry as a secret reference
(`<kid>:<nonce>:<mac>`), not the secret. The reference is new on every read, so a value that
differs between two reads does not mean that the secret changed or leaked.

Installing is often not the last step. Once the app is installed:

1. Follow `instructions`, the app's post-install steps, filled in for this agent. They can
   name changes to make in the other system, such as a webhook to add.
2. Each `settingsSchema` entry of type `oauth`, including one nested in a `section`, needs a
   person to sign in to the other system, which the API cannot do. Ask someone with access to
   it to open the agent in Agent Designer, go to **Apps**, open this app and click
   **Connect**. Its value sits at the same path in `settings` as the entry in the schema:
   `settings.<key>`, or `settings.<section key>.<key>` inside a section. It is connected once
   that value has an `accessToken` (returned redacted). `status.ok: false` means the
   connection failed and needs **Reconnect**; a missing value means it was never connected.
   Connecting re-runs the app's postInstall hook.
3. An app that imports knowledge creates knowledge bases under its own `appId`, often only
   once its connection works. Find them with `knowledge.searchKnowledgeBases`, request body
   `{"filter": {"appIds": [appId]}}`. Check each import with
   `knowledge.listKnowledgeBaseVersions`: pass the returned `knowledgeBaseId.referenceId` as
   `knowledgeBaseReferenceId` and the same `appId`. `IN_PROGRESS` is still running,
   `SUCCEEDED` is done, `FAILED` needs a look, and `CANCELED` was stopped by a cancel request.
   Both calls need `read:agents`, which a caller holding only app permissions lacks.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.AppDirectory.Get(
        context.TODO(),
        "appId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AppDirectory.Install(AppID, request) -> *mavenagigo.MarketplaceAppDetail</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Installs the app on the agent, or updates settings for an existing installation. Runs the
app's preInstall hook first: the app may store different settings than the ones sent, or
reject them with a 400. When the app names the rejected settings, the 400's `reason` is
`INVALID_SETTINGS` and its `fieldErrors` name each one; otherwise it has no `reason`. If the app returned settings and the stored settings changed while
the hook ran, answers 409; reload them and retry. Re-runs the postInstall lifecycle hook on
each call. Returns the app as `get` does once the install is
done, with its settings and post-install `instructions` filled in for the agent.

The app may not work yet. Finish its setup as `get` describes: follow `instructions`, hand
each `oauth` setting to a person to connect in Agent Designer, and check any knowledge
import.

<Note>**Required permission:** `install:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.InstallDirectoryAppRequest{
        Settings: map[string]any{
            "key": "value",
        },
    }
client.AppDirectory.Install(
        context.TODO(),
        "appId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.InstallDirectoryAppRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AppDirectory.Uninstall(AppID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Uninstalls the app from the agent, and deletes the actions and triggers it created.

<Note>**Required permission:** `install:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.AppDirectory.Uninstall(
        context.TODO(),
        "appId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AppDirectory.GetSettingDownloadURL(AppID, SettingsKey) -> *mavenagigo.GetDirectoryAppSettingDownloadURLResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a url for downloading a file app setting.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.AppDirectory.GetSettingDownloadURL(
        context.TODO(),
        "appId",
        "settingsKey",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**settingsKey:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AppDirectory.GetSettingUploadURL(AppID, SettingsKey, request) -> *mavenagigo.GetDirectoryAppSettingUploadURLResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a presigned url for uploading a file app setting before installation.
Upload the file by sending its bytes in an HTTP PUT to the returned url.
The file must be a PNG, JPEG, SVG or web font of at most 2 MB. Once uploaded, it is read back
as the key's value, including for a key that was cleared. That value, like the returned
download URL, serves the file as a download. An `<img>` element or a CSS `@font-face` rule
shows it, but a browser that opens the URL directly downloads the file and does not show it.

`settingsKey` is the setting's full path in the app's settings schema. For an image inside a
`section`, join the section's key and the image's key with a dot, such as `branding.logo`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.GetAppSettingUploadURLRequest{
        ContentLength: 1,
        ContentType: "contentType",
    }
client.AppDirectory.GetSettingUploadURL(
        context.TODO(),
        "appId",
        "settingsKey",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**settingsKey:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**contentLength:** `int` 
    
</dd>
</dl>

<dl>
<dd>

**contentType:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AppSettings
<details><summary><code>client.AppSettings.Search() -> *mavenagigo.SearchAppSettingsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for app settings which have the `$index` key set to the provided value.

Searches only the installations of the calling app, the app whose credentials make the request.

You can set the `$index` key using the Update app settings API.

<Warning>This API currently requires an organization ID and agent ID for any agent which is installed on the app. This requirement will be removed in a future update.</Warning>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.SearchAppSettingsRequest{
        Index: "index",
    }
client.AppSettings.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**index:** `string` — Will return all settings which have the `$index` key set to the provided value.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AppSettings.Get() -> map[string]any</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the settings of the calling app's installation on the agent. The calling app is the app
whose credentials make the request, so this cannot read another app's settings. Returns 404
when the calling app is not installed on the agent. To read another app's settings, use the
app directory `get` endpoint with that app's ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.AppSettings.Get(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.AppSettings.Update(request) -> map[string]any</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the settings of the calling app's installation on the agent. The calling app is the
app whose credentials make the request, so this cannot change another app's settings. To
change another app's settings, use the app directory `install` endpoint with that app's ID.

Performs a merge of the provided settings with the existing app settings.

- If a new key is provided, it will be added to the app settings.
- If an existing key is provided, it will be updated.
- No keys will be removed.

Note that if an array value is provided it will fully replace an existing value as arrays cannot be merged.

Returns the full app settings after the merge, including keys that were not in the request. This is the same object that Get app settings returns.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := map[string]any{
        "string": map[string]any{
            "key": "value",
        },
    }
client.AppSettings.Update(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `map[string]any` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Apps
<details><summary><code>client.Apps.CreateOrUpdate(request) -> *mavenagigo.AppResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create an app your organization owns, or replace one it already owns: every field the request
leaves out is cleared. To change only some fields, use `patch`. Send `categories`,
`capabilities`, `links` and `settingsSchema` every time, as `[]` when the app has none.

In `settingsSchema`, give each value its own typed entry, and use a `complexarray` for a list of
items. Do not make a person paste JSON into a `text` or `multiline` entry, and do not use the
deprecated `jsonSchema` type. See
[Choose a field type](https://developers.mavenagi.com/docs/documentation/configuration-and-integration/installation-settings#choose-a-field-type).

App IDs are unique across Maven, so an ID another organization uses, or a deleted app used, is a
409. Requesting a permission you don't hold is a 403.

A new app is in development: only your organization can see it in the app directory, and install
it on its agents with the app directory's install (`POST /v1/directory/{appId}/install`). Its code
runs as Functions, which you add with the Functions API. This API can't make the app public or
share it with other organizations. To set the app's logo, use `getLogoUploadUrl`.

It can also replace an app with a hosted deployment, made in App Studio. The app keeps its
deployment. It can't change the permissions of an app other organizations can install, because
the change would reach them with no consent (409).

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AppRequest{
        ID: "order-lookup",
        Name: "Order lookup",
        ShortDescription: mavenagigo.String(
            "Looks up an order's status.",
        ),
        Categories: []mavenagigo.AppCategory{
            mavenagigo.AppCategoryCustomerSupport,
        },
        Capabilities: []mavenagigo.AppCapability{
            mavenagigo.AppCapabilityActions,
        },
        Links: []*mavenagigo.Link{},
        SettingsSchema: []*mavenagigo.SettingsSchemaEntry{
            &mavenagigo.SettingsSchemaEntry{
                Text: &mavenagigo.TextSettingsSchemaEntry{
                    Key: "apiKey",
                    DisplayName: "API key",
                },
            },
        },
        RequestedPermissions: []string{
            "read:conversations",
        },
    }
client.Apps.CreateOrUpdate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.AppRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Apps.Get(AppID) -> *mavenagigo.App</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an app your organization owns, as `createOrUpdate` and `patch` return it. An app your
organization doesn't own, or that doesn't exist, is a 403. A deleted app is a 403 too, so to
confirm a delete, check that `search` no longer lists the app.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Apps.Get(
        context.TODO(),
        "appId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appID:** `string` — The ID of the app.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Apps.Patch(AppID, request) -> *mavenagigo.AppResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Change some fields of an app your organization owns. Fields the request leaves out keep their
values. Set a text field to null to clear it; send `[]` to empty a list.

An app your organization doesn't own, or that doesn't exist, is a 403. Requesting a permission
you don't hold is a 403. It can also change an app with a hosted deployment, made in App Studio.
The app keeps its deployment. It can't change the permissions of an app other organizations can
install, because the change would reach them with no consent (409).

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AppPatchRequest{}
client.Apps.Patch(
        context.TODO(),
        "appId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appID:** `string` — The ID of the app to change.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.AppPatchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Apps.Search(request) -> *mavenagigo.AppsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the apps your organization owns, newest first unless `sortDesc` is false, with how many
agents each is installed on. Includes each agent's own app, which holds that agent's Functions.
Each result is a summary: `get` returns the app's full description, settings schema and
instructions.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AppsSearchRequest{}
client.Apps.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.AppsSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Apps.Delete(AppID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an app your organization owns. An app your organization doesn't own, or that doesn't exist,
is a 403.

An app that is still installed on any agent can't be deleted: uninstall it everywhere first, or
the request fails with a 409. Its `installCount` says how many agents have it, and the app
directory shows whether a given agent does; uninstall it from each with the app directory's
uninstall (`DELETE /v1/directory/{appId}/install`). That includes agents in other organizations
an app is public or shared with, which only those organizations can uninstall.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Apps.Delete(
        context.TODO(),
        "appId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appID:** `string` — The ID of the app to delete.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Apps.GetLogoUploadURL(AppID, request) -> *mavenagigo.AppLogoUploadURLResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a URL to upload the logo of an app your organization owns. Upload the file with an HTTP PUT
of its bytes to `uploadUrl`, with the `Content-Type` and `Content-Length` of this request and
the header `x-ms-blob-type: BlockBlob`. Some storage needs that header, and all storage accepts
it. The file must be a PNG, JPEG or SVG of at most 2 MB. The upload replaces the app's logo
immediately: no other call is necessary. The upload URL is valid for a short time only.

`logoUrl` returns only a PNG, JPEG or SVG of at most 2 MB. If you upload a different file, the
app has no logo. `logoUrl` serves the file as a download. An `<img>` element shows it, but a
browser that opens the URL directly downloads the file and does not show it.

`get`, `createOrUpdate` and `patch` return the logo as `logoUrl`. When the app has no logo,
`logoUrl` is not set. To remove the logo, use `deleteLogo`. This endpoint and `deleteLogo` also
work on an app with a hosted deployment, made in App Studio.

An app your organization doesn't own, or that doesn't exist, is a 403. A different file type, or
a file larger than 2 MB, is a 400.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AppLogoUploadURLRequest{
        ContentType: "image/png",
        ContentLength: 20480,
    }
client.Apps.GetLogoUploadURL(
        context.TODO(),
        "order-lookup",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appID:** `string` — The ID of the app.
    
</dd>
</dl>

<dl>
<dd>

**contentType:** `string` — The file's media type, `image/png`, `image/jpeg` or `image/svg+xml`.
    
</dd>
</dl>

<dl>
<dd>

**contentLength:** `int` — The file's size in bytes, at most 2097152 (2 MB).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Apps.DeleteLogo(AppID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove the logo of an app your organization owns. After this, `get` returns no `logoUrl`. An app
with no logo is not an error. An app your organization doesn't own, or that doesn't exist, is a
403.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Apps.DeleteLogo(
        context.TODO(),
        "appId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appID:** `string` — The ID of the app.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Assets
<details><summary><code>client.Assets.InitiateUpload(request) -> *mavenagigo.InitiateAssetUploadResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Initiate an upload. 
Returns a pre-signed URL for direct file upload and an asset ID for subsequent operations.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.InitiateAssetUploadRequest{
        Type: "type",
    }
client.Assets.InitiateUpload(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.InitiateAssetUploadRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Assets.CommitUpload(AssetReferenceID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Commit an upload after successful file transfer.
Updates the asset status and makes it available for use.

An asset is committed once. Committing it again with the same checksum is safe while its file
is unchanged, so a client can retry a commit; a different checksum returns a 409. Once
committed, don't write to the upload URL again, even with the same bytes: committing after
that may return a 409, and the file then has to be uploaded as a new asset.

Commit within 30 minutes after the upload URL expires. A first commit after that returns a
409, and the file has to be uploaded as a new asset.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CommitAssetUploadRequest{}
client.Assets.CommitUpload(
        context.TODO(),
        "assetReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**assetReferenceID:** `string` — The reference ID of the asset to commit (provided by the initiate call). All other entity ID fields are inferred from the API request.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.CommitAssetUploadRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Capabilities
<details><summary><code>client.Capabilities.GetCapability(CapabilityType, ReferenceID) -> *mavenagigo.CapabilityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetch one of an agent's capabilities by its type and reference ID.

The response carries the same fields the capability's own API returns, so an Action read
here and an Action read from the Actions API are the same object. Intelligent Fields are the
one exception: their own API also returns the charters referencing the field, which this
endpoint leaves out.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.GetCapabilityByTypeRequest{}
client.Capabilities.GetCapability(
        context.TODO(),
        mavenagigo.CapabilityTypeAction.Ptr(),
        "referenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**capabilityType:** `*mavenagigo.CapabilityType` — Which kind of capability to fetch.
    
</dd>
</dl>

<dl>
<dd>

**referenceID:** `string` — The capability's reference ID, unique within its type and app.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` 

The app that owns the capability. Defaults to the calling app, which is what an app
managing its own capabilities wants.
    
</dd>
</dl>

<dl>
<dd>

**variantReferenceID:** `*string` 

The agent variant to read an intelligent field through, by reference ID.
Required for an intelligent field on an agent with versioned intelligent fields; a
request that omits it there is rejected with reason `VARIANT_REQUIRED`. Otherwise,
if omitted, the agent's only variant is used, as its snapshot has it. When a variant
is named, its staged edits are included: a field with a staged edit is returned at
that edit, a field created in the variant is returned, and a field deleted in the
variant, whether the delete is staged or already in its snapshot, returns 404.
The other capability types aren't versioned and are the same in every variant,
though a named variant must still exist.
    
</dd>
</dl>

<dl>
<dd>

**variantAppID:** `*string` — The app that owns the agent variant. Defaults to the calling app.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Capabilities.PatchCapability(CapabilityType, ReferenceID, request) -> *mavenagigo.CapabilityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Change the fields every capability has, whatever kind it is: whether the agent uses it,
its name and its description. Setting `status` is the publish and unpublish operation.
Only the fields present in the request body are changed.

An intelligent field's name cannot be changed after creation, so `name` is rejected for
one. An action, trigger or conversation kickoff takes a `name` or `description` only when
it has a `functionBinding`; for one without, the request fails with a 400. The app that
registered such a capability sets its name and description, and registers them again
when it is installed or updated. Settings particular to a kind are changed through that
capability's own API.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.PatchCapabilityByTypeRequest{}
client.Capabilities.PatchCapability(
        context.TODO(),
        mavenagigo.CapabilityTypeAction.Ptr(),
        "referenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**capabilityType:** `*mavenagigo.CapabilityType` — Which kind of capability to update.
    
</dd>
</dl>

<dl>
<dd>

**referenceID:** `string` — The capability's reference ID, unique within its type and app.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The app that owns the capability. Defaults to the calling app.
    
</dd>
</dl>

<dl>
<dd>

**variantReferenceID:** `*string` 

The agent variant to stage an intelligent field's status change in, by reference ID.
Required for an intelligent field on an agent with versioned intelligent fields; a
request that omits it there is rejected with reason `VARIANT_REQUIRED`.
The other capability types aren't versioned and are the same in every variant,
though a named variant must still exist.
    
</dd>
</dl>

<dl>
<dd>

**variantAppID:** `*string` — The app that owns the agent variant. Defaults to the calling app.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*mavenagigo.CapabilityStatus` 

Whether the agent uses this capability. Use ACTIVE to start and INACTIVE to stop;
deleting is done through the delete endpoint, so DELETED is rejected here.
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — The capability's display name. Must not be blank.
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` 

What the capability does. Must not be blank. An intelligent field's description
is at most 1024 characters.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Capabilities.DeleteCapability(CapabilityType, ReferenceID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete one of an agent's capabilities. The agent stops using it, and it stops being
addressable: a later get, patch or delete of the same capability is a 404, and it no longer
appears in search.

With `variantReferenceId`, an intelligent field's delete is staged in that variant instead,
and takes effect when the variant is committed. Until then the agent keeps using the field,
and only a later patch or delete through the same variant is a 404.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.DeleteCapabilityByTypeRequest{}
client.Capabilities.DeleteCapability(
        context.TODO(),
        mavenagigo.CapabilityTypeAction.Ptr(),
        "referenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**capabilityType:** `*mavenagigo.CapabilityType` — Which kind of capability to delete.
    
</dd>
</dl>

<dl>
<dd>

**referenceID:** `string` — The capability's reference ID, unique within its type and app.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The app that owns the capability. Defaults to the calling app.
    
</dd>
</dl>

<dl>
<dd>

**variantReferenceID:** `*string` 

The agent variant to stage an intelligent field's delete in, by reference ID.
Required for an intelligent field on an agent with versioned intelligent fields; a
request that omits it there is rejected with reason `VARIANT_REQUIRED`.
The other capability types aren't versioned and are the same in every variant,
though a named variant must still exist.
    
</dd>
</dl>

<dl>
<dd>

**variantAppID:** `*string` — The app that owns the agent variant. Defaults to the calling app.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Capabilities.SimulateCapability(CapabilityType, ReferenceID, request) -> *mavenagigo.CapabilitySimulationResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Run one of an agent's capabilities once, as a simulation, and return what it produced.

The caller supplies everything the capability reads, so it runs in isolation: no
conversation or agent user has to exist first. The capability's app is called with mode
`SIMULATION`. What the app does in that mode is up to the app, and the platform does not
stop it from acting on real systems.

A simulated run is not recorded. It returns its result here and never appears in
capability execution search.

Actions, conversation kickoffs and event triggers can be simulated today. An event trigger
is given one event the caller describes in full; the event is never stored, and its user
does not have to exist. Intelligent fields cannot be simulated.

<Note>**Required permission:** `create:simulations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.SimulateCapabilityByTypeRequest{
        Body: &mavenagigo.CapabilitySimulationInput{
            Action: &mavenagigo.ActionSimulationInput{},
        },
    }
client.Capabilities.SimulateCapability(
        context.TODO(),
        mavenagigo.CapabilityTypeAction.Ptr(),
        "referenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**capabilityType:** `*mavenagigo.CapabilityType` — Which kind of capability to simulate. Must match the body's `capabilityType`.
    
</dd>
</dl>

<dl>
<dd>

**referenceID:** `string` — The capability's reference ID, unique within its type and app.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The app that owns the capability. Defaults to the calling app.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.CapabilitySimulationInput` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Capabilities.CheckForUpgrade(CapabilityType, ReferenceID) -> *mavenagigo.CapabilityUpgradeCheck</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Compare the Function version a capability is bound to with its Function's published
version, and list how the published version's parameters differ from the bound one's.

An upgrade is available when the capability is bound, its Function has not been deleted,
and the Function's published version was created after the bound one. Adopt it by patching
the capability's `functionBinding` through its own API, with an Action's
`userFormParameters` in the same request when the parameters change.

Only Actions, Triggers and Conversation Kickoffs can be bound to a Function, so any other
type is rejected with a 400.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CheckCapabilityForUpgradeRequest{}
client.Capabilities.CheckForUpgrade(
        context.TODO(),
        mavenagigo.CapabilityTypeAction.Ptr(),
        "referenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**capabilityType:** `*mavenagigo.CapabilityType` — Which kind of capability to check.
    
</dd>
</dl>

<dl>
<dd>

**referenceID:** `string` — The capability's reference ID, unique within its type and app.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The app that owns the capability. Defaults to the calling app.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Capabilities.SearchCapabilities(request) -> *mavenagigo.CapabilitiesSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search an agent's capabilities of every kind at once, newest first by default.

Returns the fields every capability shares. Fetch one by its type and reference ID for the
settings particular to its kind.

Sorting by `NAME` or `TYPE` instead orders ascending unless `sortDesc` says otherwise;
`sortDesc` overrides the default either way.

Deleted capabilities are never returned.

Pagination is limited to the first 10,000 matching capabilities: `(page + 1) * size` must
not exceed 10,000, and a request beyond that is rejected with a 400. Add filters to reach
later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CapabilitiesSearchRequest{}
client.Capabilities.SearchCapabilities(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**capabilityTypes:** `[]*mavenagigo.CapabilityType` — Only return capabilities of these kinds. Omit for every kind.
    
</dd>
</dl>

<dl>
<dd>

**statuses:** `[]*mavenagigo.CapabilityStatus` 

Only return capabilities the agent does or does not use. Deleted capabilities are
never searchable, so `DELETED` is rejected here rather than matching nothing.
    
</dd>
</dl>

<dl>
<dd>

**appIDs:** `[]string` — Only return capabilities owned by these apps.
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Only return capabilities whose name matches this text.
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — Only return capabilities whose description matches this text.
    
</dd>
</dl>

<dl>
<dd>

**userInteractionRequired:** `*bool` 

Only return capabilities that do or do not require user interaction. Only Actions
can require it, so filtering on true returns Actions alone.
    
</dd>
</dl>

<dl>
<dd>

**functionIDs:** `[]*mavenagigo.EntityIDWithoutAgent` 

Only return capabilities bound to one of these Functions, at any version. Each ID
has `type` `FUNCTION` and names the Function by its `appId` and `referenceId`, as
a capability's `functionBinding.functionId` does. Only Actions, Triggers and
Conversation Kickoffs can be bound to a Function. At most 50.
    
</dd>
</dl>

<dl>
<dd>

**sortID:** `*mavenagigo.CapabilitySortField` — The field to sort by. Defaults to when the capability was created.
    
</dd>
</dl>

<dl>
<dd>

**variantID:** `*mavenagigo.EntityIDWithoutAgent` 

The agent variant to read intelligent field versions through. Required on an agent
with versioned intelligent fields unless `capabilityTypes` excludes them; a
request that omits it there is rejected with reason `VARIANT_REQUIRED`. Otherwise,
if omitted, the agent's only variant is used, as its snapshot has it. When a
variant is named, its staged edits are included: each field is listed once, at its
staged edit if it has one, and a field deleted in the variant, whether the delete is
staged or already in its snapshot, is left out.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Capabilities.SearchCapabilityExecutions(request) -> *mavenagigo.CapabilityExecutionsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the recorded runs of an agent's capabilities, newest first by default. An execution
is one run of one capability for one subject, with its outcome and timing: an Event
Trigger notifying its app, or a Conversation Kickoff running when a conversation started.

Pass a conversation in `subjectIds` to get the executions recorded against it. An
`EVENT_CREATED` trigger records the event as its subject, so pass the event's ID to find
those.

Results can trail a run by a few seconds. Executions are searchable for 90 days.

Pagination is limited to the first 10,000 matching executions: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow `createdAfter` and
`createdBefore` to reach later results.

Each execution includes `message` only when the caller also has `read:conversations`.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CapabilityExecutionsSearchRequest{
        SubjectIDs: []*mavenagigo.EntityID{
            &mavenagigo.EntityID{
                ReferenceID: "conversation-123",
                AppID: "zendesk",
                OrganizationID: "acme",
                AgentID: "support",
                Type: mavenagigo.EntityTypeConversation,
            },
        },
    }
client.Capabilities.SearchCapabilityExecutions(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subjectIDs:** `[]*mavenagigo.EntityID` 

Only return executions for these subjects: conversations, inbox items or events.
Same shape as the `subjectId` on a returned execution. At most 100 ids.

Filtering by feedback is not supported and is rejected with a 400. Feedback
subjects come only from deprecated `FEEDBACK_CREATED` triggers; switch those to
`EVENT_CREATED` triggers, whose event subjects can be filtered on.
    
</dd>
</dl>

<dl>
<dd>

**capabilityTypes:** `[]*mavenagigo.CapabilityType` 

Only return executions of these kinds of capability. Event Triggers and
Conversation Kickoffs record executions today.
    
</dd>
</dl>

<dl>
<dd>

**capabilityIDs:** `[]*mavenagigo.EntityID` 

Only return executions of these capabilities. Same shape as the `capabilityId` on
a returned execution. At most 100 ids.
    
</dd>
</dl>

<dl>
<dd>

**statuses:** `[]*mavenagigo.CapabilityExecutionStatus` — Only return executions in these states.
    
</dd>
</dl>

<dl>
<dd>

**simulationFilter:** `*mavenagigo.SimulationFilter` 

Whether to include executions from simulations. Defaults to `ALL`, so a
simulation conversation's executions are found by its ID like any other.
    
</dd>
</dl>

<dl>
<dd>

**createdAfter:** `*time.Time` — Only return executions whose `createdAt` is on or after this timestamp.
    
</dd>
</dl>

<dl>
<dd>

**createdBefore:** `*time.Time` — Only return executions whose `createdAt` is on or before this timestamp.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Charters
<details><summary><code>client.Charters.CreateOrUpdate(request) -> *mavenagigo.CharterResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new charter or update an existing one. Charters are governing
documents that combine a precondition (when the charter applies), a manual
(what the LLM should do), and the knowledge bases and actions the charter
makes available.

The response is the saved charter. Report its ID and `status` to whoever asked for the
change: the ID names the charter in later calls, and only an active charter applies.

All charters in an agent form a tree (forest / multi-roots). When a
charter is matched on a round, all its ancestor charters will be
incorporated. Non-leaf charters are referred to as a charter group.

Charters may specify a 0-indexed custom `userRank` that indicates
preferences among its siblings. The rank is currently only meaningful
for leaf charters as we enforce mutual exclusion among the leafs and
pick only the highest ranked (lowest numerical value) leaf to include in
the round. userRank may have gaps.

A charter saved as `ACTIVE` applies to the agent's conversations from its next reply. Create a new
charter `INACTIVE` and activate it with `patch` once its manual, precondition and references are
complete. An agent has a limit on how many charters can be `ACTIVE` at once. A change into `ACTIVE`
past that limit is rejected with a 400 whose message gives the limit; charters that are already
`ACTIVE` stay editable. `childrenExclusionPolicy` is not part of this request; set it with `patch`.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CharterRequest{
        CharterID: &mavenagigo.EntityIDBase{
            ReferenceID: "cancellation-flow",
        },
        Name: "Cancellation Flow",
        Manual: mavenagigo.String(
            "Guide the user through the cancellation process with empathy. Always confirm their intent before proceeding.",
        ),
        Precondition: &mavenagigo.Precondition{},
        Status: mavenagigo.CharterStatusActive,
        Type: mavenagigo.CharterTypeStandard.Ptr(),
        References: &mavenagigo.CharterReferences{
            KnowledgeBases: []*mavenagigo.CharterKnowledgeBaseReference{},
            ActionIDs: []*mavenagigo.EntityID{},
        },
    }
client.Charters.CreateOrUpdate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.CharterRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Charters.Get(CharterReferenceID) -> *mavenagigo.CharterResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a charter by its reference ID.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CharterGetRequest{}
client.Charters.Get(
        context.TODO(),
        "cancellation-flow",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**charterReferenceID:** `string` — The reference ID of the charter to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the charter to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**variantReferenceID:** `*string` 

The agent variant reference ID to read the charter through. Its staged edits are
included: a charter with a staged edit is read at that edit, a charter created in the
variant is included, and a charter deleted in the variant, whether the delete is
staged or already in its snapshot, is a 404, as is one the variant doesn't carry. If
not provided, the request is rejected with `VARIANT_REQUIRED` while charters are
versioned for the agent, and otherwise reads through the agent's single variant, as
its snapshot has it, or the published charters while variant reads are off.
    
</dd>
</dl>

<dl>
<dd>

**variantAppID:** `*string` — The App ID of the agent variant reference. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Charters.Patch(CharterReferenceID, request) -> *mavenagigo.CharterResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable fields on a charter. Only provided fields are modified.

To move a charter within the tree, set `parentCharterId`.
To promote to root level, set `parentCharterId` explicitly to null.

**Status behavior**:
  - Setting `status` to `INACTIVE` applies only to the targeted charter;
    it does not cascade to descendants. However, its descendants will no
    longer be incorporated at runtime.
  - Setting `status` to `ACTIVE` applies only to the targeted charter.
    The caller is responsible for ensuring ancestor charters are also `ACTIVE`
    if the full subtree should be reachable at runtime.

**userRank conflict resolution**: When `userRank` is set to a value already held by a
sibling, siblings at that rank and above are shifted up by 1 (like linked list semantics).
The caller does not need to manage uniqueness explicitly.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CharterPatchRequest{
        Precondition: &mavenagigo.Precondition{},
        Status: mavenagigo.CharterStatusActive.Ptr(),
    }
client.Charters.Patch(
        context.TODO(),
        "cancellation-flow",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**charterReferenceID:** `string` — The reference ID of the charter to patch.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the charter to update. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — The display name of the charter. At most 64 characters.
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — A plain text description, at most 1,024 characters. Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**manual:** `*string` — The instruction text. Its length is limited; a longer manual is rejected with a 400 whose message gives the limit. Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**parentCharterID:** `*mavenagigo.EntityID` 

Move this charter to a new parent. Omit to leave the current parent unchanged.
To promote this charter to root level instead, set the field explicitly to null.

The resulting tree must remain acyclic. A move that would make this charter its own
ancestor is rejected with a 400 and leaves the tree unchanged.
    
</dd>
</dl>

<dl>
<dd>

**precondition:** `*mavenagigo.Precondition` 

The rule controlling when this charter applies. Replaces the charter's existing
rule outright -- this is not a merge. Set to null to make this charter a
wildcard, removing the rule. Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*mavenagigo.CharterStatus` 

The lifecycle status of this charter. A change to `ACTIVE` is rejected with a 400 once the
agent has reached its limit of `ACTIVE` charters.
    
</dd>
</dl>

<dl>
<dd>

**childrenExclusionPolicy:** `*mavenagigo.CharterChildrenExclusionPolicy` 

Whether this charter's children mutually exclude each other.
Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**userRank:** `*int` 

User-defined rank among siblings. When combined with `parentCharterId`,
the rank is interpreted relative to the **new** sibling group, not the
current one. Siblings in the destination at or above the target rank are
shifted up by 1. Omit to keep the current rank value (which will still
be applied to the new sibling group if `parentCharterId` is also changing).
    
</dd>
</dl>

<dl>
<dd>

**references:** `*mavenagigo.CharterPatchReferences` 

Context items (knowledge bases and actions) this charter makes available.
Each sub-field is independently optional — omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**variantID:** `*mavenagigo.EntityIDWithoutAgent` 

The agent variant this patch is scoped to. While charters are versioned for the
agent, the patch is applied to the charter as this variant sees it and staged in
its working set rather than applied to the agent's live configuration, and a patch
that names no variant is rejected with `VARIANT_REQUIRED`. While they aren't, a
patch that names a variant is rejected. An unknown variant is a 404.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Charters.Delete(CharterReferenceID) -> *mavenagigo.CharterResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a charter and all of its descendants recursively.

The charter must be set to `INACTIVE` before it can be deleted. This prevents accidental
deletion of active charters. Descendant charters may be in any status — they will be
soft-deleted regardless.

Deleted charters are excluded from list results but can be retrieved by ID for archival purposes.

Deleted charters cannot be modified.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CharterDeleteRequest{}
client.Charters.Delete(
        context.TODO(),
        "cancellation-flow",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**charterReferenceID:** `string` — The reference ID of the charter to delete.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the charter to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**variantReferenceID:** `*string` 

The reference ID of the agent variant this delete is scoped to. While charters are
versioned for the agent, the deletion is staged in that variant's working set
instead of being applied to the agent's live configuration, and a delete that names
no variant is rejected with `VARIANT_REQUIRED`.

While they aren't, omit this parameter to delete directly from the agent; naming a
variant then is rejected.
    
</dd>
</dl>

<dl>
<dd>

**variantAppID:** `*string` — The App ID of the agent variant named by `variantReferenceId`. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Charters.Search(request) -> *mavenagigo.CharterSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for charters matching the provided filters. Supports filtering by
referenced action IDs and knowledge base IDs to find charters that make
specific context items available.

Returns both ACTIVE and INACTIVE charters (DELETED charters are excluded). Each result is a
summary without `description`, `manual`, `references` or `userRank`; read those with `get`.

Results are ordered by the `sort` field (defaults to CreatedAt). Use `sortDesc`
to control direction (defaults to descending). An empty filter list is
equivalent to omitting the field (no filter applied).

Pagination is limited to the first 10,000 matching charters: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CharterSearchRequest{
        Page: mavenagigo.Int(
            0,
        ),
        Size: mavenagigo.Int(
            20,
        ),
    }
client.Charters.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.CharterSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Charters.GetAncestors(CharterReferenceID) -> *mavenagigo.CharterAncestorsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return a flat list containing the specified charter and all of its ancestors
up to the root. Useful for rendering tree context around search results.

Each entry is a full charter, so an ancestor's references and precondition are
readable without a follow-up request per level.

The list is always finite: charter hierarchies are acyclic, so a charter is never its own
ancestor and the walk to the root terminates.

Returns 404 if the charter does not exist or is deleted.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CharterGetAncestorsRequest{}
client.Charters.GetAncestors(
        context.TODO(),
        "cancellation-step-1",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**charterReferenceID:** `string` — The reference ID of the charter. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the charter. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**variantReferenceID:** `*string` 

The agent variant reference ID to read the ancestors through. Its staged edits are
included: a charter with a staged edit is read at that edit, a charter created in the
variant is included, and a charter deleted in the variant, whether the delete is
staged or already in its snapshot, is a 404, as is one the variant doesn't carry. If
not provided, the request is rejected with `VARIANT_REQUIRED` while charters are
versioned for the agent, and otherwise reads through the agent's single variant, as
its snapshot has it, or the published charters while variant reads are off.
    
</dd>
</dl>

<dl>
<dd>

**variantAppID:** `*string` — The App ID of the agent variant reference. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Charters.ListChildren(request) -> *mavenagigo.CharterListChildrenResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Batch fetch direct children of the specified parent charters. Returns one
group per requested parent in the same order as parentIds, with grandchild
IDs populated on each child for expandability signals.

Pass an empty parentIds list to fetch all root-level charters for the agent.
Intended to be used for easy BFS traversal, though calling with parents
at mixed levels are allowed. Roots and specific parents cannot be mixed
in one request.

DELETED charters are never returned.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CharterListChildrenRequest{
        ParentIDs: []*mavenagigo.EntityID{},
    }
client.Charters.ListChildren(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.CharterListChildrenRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## ConversationKickoffs
<details><summary><code>client.ConversationKickoffs.CreateOrUpdate(request) -> *mavenagigo.ConversationKickoff</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Register or update one of the calling app's Conversation Kickoffs for this agent. An app may
hold multiple independent installs, and any number of an agent's kickoffs may run at once.

A newly installed kickoff starts inactive, so installing one never changes an agent's
behaviour on its own. Updating an existing one rewrites its name and description and leaves
its status alone, so re-registering on every install refresh never deactivates a kickoff
that is already live. Use the capability APIs to activate it, and to read, search or delete
it afterwards.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CreateConversationKickoffRequest{
        KickoffID: &mavenagigo.EntityIDBase{
            ReferenceID: "greet-returning-customer",
        },
        Name: "Greet returning customer",
        Description: mavenagigo.String(
            "Looks up the customer's open orders before the agent's first reply",
        ),
    }
client.ConversationKickoffs.CreateOrUpdate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**kickoffID:** `*mavenagigo.EntityIDBase` 

ID that uniquely identifies this Conversation Kickoff. Must be unique within the
calling app.
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — The kickoff's display name, shown to whoever manages the agent.
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — What the kickoff does, shown to whoever manages the agent.
    
</dd>
</dl>

<dl>
<dd>

**functionBinding:** `*mavenagigo.FunctionVersionBinding` 

The Function version to bind this kickoff to. A bound kickoff runs exactly this
version. Omitting it keeps the kickoff's existing binding.

Bind a Function only to a kickoff that your own app created, for example through Agent
Designer or the Maven MCP server. An installed app registers its kickoffs again on every
install and update, which replaces what it set, so a kickoff it owns can stop matching the
Function. To run new code in place of such a kickoff, create a new kickoff owned by your app
and bind that. The Function itself can belong to any app.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ConversationKickoffs.Patch(KickoffReferenceID, request) -> *mavenagigo.ConversationKickoff</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a Conversation Kickoff's Function binding: bind it to another version of its
Function, such as a newer release or an earlier one, or unbind it.

The `appId` field can be provided to update a kickoff owned by a different app. All other
fields overwrite the existing value only if provided.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.PatchConversationKickoffRequest{}
client.ConversationKickoffs.Patch(
        context.TODO(),
        "kickoffReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**kickoffReferenceID:** `string` — The reference ID of the Conversation Kickoff to patch.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the kickoff to patch. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**functionBinding:** `*mavenagigo.FunctionVersionBinding` 

The Function version to bind this kickoff to. A null value unbinds it, so the app's
own handler runs it again.

Bind a Function only to a kickoff that your own app created, for example through Agent
Designer or the Maven MCP server. An installed app registers its kickoffs again on every
install and update, which replaces what it set, so a kickoff it owns can stop matching the
Function. To run new code in place of such a kickoff, create a new kickoff owned by your app
and bind that. The Function itself can belong to any app.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Conversation
<details><summary><code>client.Conversation.Initialize(request) -> *mavenagigo.InitializeConversationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Initialize a new conversation.
Only required if the ask request wishes to supply conversation level data or when syncing to external systems.

Conversations can not be modified using this API. If the conversation already exists then the existing conversation will be returned.

The conversation belongs to the calling app. Whether it is a simulation is fixed here, when it is created: pass
`simulationContext` to make it one.

After initialization,
- metadata can be changed using the `updateConversationMetadata` API.
- messages can be added to the conversation with the `appendNewMessages`, `askSync` or `ask` APIs.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ConversationRequest{
        ConversationID: &mavenagigo.EntityIDBase{
            ReferenceID: "conversation-0",
        },
        Messages: []*mavenagigo.ConversationMessageRequest{},
    }
client.Conversation.Initialize(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ConversationRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.Patch(ConversationID, request) -> *mavenagigo.ConversationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable conversation fields.

The `appId` field can be provided to update a conversation owned by a different app.
All other fields will overwrite the existing value on the conversation only if provided.

A closed conversation (`open` set to false) cannot be reopened: a patch setting `open` to true
returns a 400. Its other fields can still be patched.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ConversationPatchRequest{
        LlmEnabled: mavenagigo.Bool(
            true,
        ),
    }
client.Conversation.Patch(
        context.TODO(),
        "conversation-0",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversationID:** `string` — The ID of the conversation to patch
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.ConversationPatchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.Get(ConversationID) -> *mavenagigo.ConversationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a conversation with its messages. Search results have no messages, so get each
conversation you need to review before you say why the agent answered as it did.

<Note>**Required permission:** `read:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ConversationGetRequest{}
client.Conversation.Get(
        context.TODO(),
        "conversationId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversationID:** `string` — The ID of the conversation to get
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the conversation to get. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**translationLanguage:** `*string` — The language to translate the conversation analysis into
    
</dd>
</dl>

<dl>
<dd>

**includeLogic:** `*bool` — Whether to return `logic` on each message. Defaults to `true`. Pass `false` to leave it out, which makes the response much smaller. On a bot message, its `knowledge` item lists the documents the agent reviewed and used, including ones without a URL that `metadata.sources` leaves out. On a user message, its `piiRedactions` lists the parts of the text that PII redaction masked and the category that matched each, so keep the default when you need to say why a message shows as masked.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.Delete(ConversationID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Wipes the user content from a conversation.
The conversation and its ID still exist afterwards, and so does its non-content data, so it still counts in metrics.
The conversation is sealed against further writes as soon as this call returns: adding or changing messages fails with `409 Conflict`, and so does deleting it again once the wipe has finished.
The call answers `202 Accepted` and the wipe finishes on its own shortly after. Until it does, getting or searching the conversation can still return its original message text.

Simulation conversations will no longer be visible in search results nor metrics.
Non-simulation conversations remain visible; they cannot be fully removed from the system.

<Warning>This is a destructive operation and cannot be undone. <br/><br/>
What is wiped: the conversation's `subject` and `analysis.agentResponse` are cleared, and `analysis.userRequest` is replaced with `reason`.
Every message's text, from the user and the agent alike, is replaced with `reason`, and its attachments and attachment warnings, follow-up questions, backend LLM prompt and history, the data actions returned, and action arguments are cleared.
Evaluation results for the conversation are deleted, the payloads recorded on its trigger and action executions are cleared, and the message recorded on each of its Conversation Kickoff executions is cleared. <br/><br/>
What is kept: the conversation's metadata, each message's charts, structured answer and app-supplied metadata, the conversation's intelligent field values, its feedback and events, and the users who took part. To wipe a user's data, use `DELETE /users/{userId}` or `DELETE /agentusers/{agentUserId}`.</Warning>

<Note>**Required permission:** `delete:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ConversationDeleteRequest{
        Reason: "GDPR deletion request 1234.",
    }
client.Conversation.Delete(
        context.TODO(),
        "conversation-0",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversationID:** `string` — The ID of the conversation to delete
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the conversation to delete. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**reason:** `string` — The reason for deleting the conversation. It replaces the text of every message in the conversation, and the conversation's `analysis.userRequest`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.AppendNewMessages(ConversationID, request) -> *mavenagigo.ConversationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Append messages to an existing conversation. The conversation must be initialized first. If a message with the same ID already exists, it will be ignored. Messages do not allow modification.

A closed conversation (`open` set to false) takes no new messages and returns a 400.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := []*mavenagigo.ConversationMessageRequest{
        &mavenagigo.ConversationMessageRequest{
            ConversationMessageID: &mavenagigo.EntityIDBase{
                ReferenceID: "x",
            },
            UserID: &mavenagigo.EntityIDBase{
                ReferenceID: "x",
            },
            Text: "text",
            UserMessageType: mavenagigo.UserConversationMessageTypeUser,
        },
        &mavenagigo.ConversationMessageRequest{
            ConversationMessageID: &mavenagigo.EntityIDBase{
                ReferenceID: "x",
            },
            UserID: &mavenagigo.EntityIDBase{
                ReferenceID: "x",
            },
            Text: "text",
            UserMessageType: mavenagigo.UserConversationMessageTypeUser,
        },
    }
client.Conversation.AppendNewMessages(
        context.TODO(),
        "conversationId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversationID:** `string` — The ID of the conversation to append messages to
    
</dd>
</dl>

<dl>
<dd>

**request:** `[]*mavenagigo.ConversationMessageRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.Ask(ConversationID, request) -> *mavenagigo.ConversationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated: use `askSync`, which takes the same request and returns only the agent's reply instead of the
whole conversation.

Get an answer from Maven for a given user question. If the user question or its answer already exists,
they will be reused and will not be updated. Messages do not allow modification once generated.

If no conversation with this ID exists for the calling app, `ask` creates one, and it is live, not a simulation:
its actions run against real systems. To test without acting on real systems, call `initialize` first with a
`simulationContext` whose `defaultActionBehavior` is a `fixedResponse`. The lookup uses the calling app only, so
the ID of a conversation another app created starts a new conversation under the calling app rather than
continuing that one.

The response leaves out each message's `logic`. Its `summary` and `analysis` are calculated on a delay, so they
may not reflect this answer yet (for example `summary.matchedCharterIds` or `analysis.intelligentFieldValues`);
read them later with `get`.

A closed conversation (`open` set to false) takes no new questions and returns a 400.

Concurrency Behavior:
- If another API call is made for the same user question while a response is mid-stream, partial answers may be returned.
- The second caller will receive a truncated or partial response depending on where the first stream is in its processing. The first caller's stream will remain unaffected and continue delivering the full response.

Known Limitation:
- The API does not currently expose metadata indicating whether a response or message is incomplete. This will be addressed in a future update.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AskRequest{
        ConversationMessageID: &mavenagigo.EntityIDBase{
            ReferenceID: "message-0",
        },
        UserID: &mavenagigo.EntityIDBase{
            ReferenceID: "user-0",
        },
        Text: mavenagigo.String(
            "How do I reset my password?",
        ),
        Attachments: []*mavenagigo.AttachmentRequest{
            &mavenagigo.AttachmentRequest{
                Type: "image/png",
                Content: []byte("iVBORw0KGgo..."),
            },
        },
        TransientData: map[string]string{
            "userToken": "abcdef123",
            "queryApiKey": "foobar456",
        },
        Timezone: mavenagigo.String(
            "America/New_York",
        ),
    }
client.Conversation.Ask(
        context.TODO(),
        "conversation-0",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversationID:** `string` — The ID of a new or existing conversation to use as context for the question
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.AskRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.AskSync(ConversationID, request) -> *mavenagigo.BotMessage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an answer from Maven for a given user question, and return only the agent's reply to it. It takes the same
request as `ask`, which returns the whole conversation. If the user question or its answer already
exists, they will be reused and will not be updated.

If no conversation with this ID exists for the calling app, `askSync` creates one, and it is live, not a
simulation: its actions run against real systems. To test without acting on real systems, call `initialize`
first with a `simulationContext` whose `defaultActionBehavior` is a `fixedResponse`. The lookup uses only the calling
app. An ID from another app's conversation starts a new conversation under the calling app.

The reply has no `logic`. To read the `logic`, the `summary` or the `analysis`, call `get`.

A closed conversation (`open` set to false) takes no new questions and returns a 400. A conversation with
`llmEnabled` set to false records the question and returns a 400, since the agent writes no reply.

Concurrency Behavior:
- If another API call is made for the same user question while a response is mid-stream, partial answers may be returned.
- The second caller will receive a truncated or partial response depending on where the first stream is in its processing. The first caller's stream will remain unaffected and continue delivering the full response.

Known Limitation:
- The API does not currently expose metadata indicating whether a response or message is incomplete. This will be addressed in a future update.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AskRequest{
        ConversationMessageID: &mavenagigo.EntityIDBase{
            ReferenceID: "message-0",
        },
        UserID: &mavenagigo.EntityIDBase{
            ReferenceID: "user-0",
        },
        Text: mavenagigo.String(
            "How do I reset my password?",
        ),
        Attachments: []*mavenagigo.AttachmentRequest{
            &mavenagigo.AttachmentRequest{
                Type: "image/png",
                Content: []byte("iVBORw0KGgo..."),
            },
        },
        TransientData: map[string]string{
            "userToken": "abcdef123",
            "queryApiKey": "foobar456",
        },
        Timezone: mavenagigo.String(
            "America/New_York",
        ),
    }
client.Conversation.AskSync(
        context.TODO(),
        "conversation-0",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversationID:** `string` — The ID of a new or existing conversation to use as context for the question
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.AskRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.AskStream(ConversationID, request) -> mavenagigo.StreamResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an answer from Maven for a given user question with a streaming response. The response will be sent as a stream of events.
The text portions of stream responses should be concatenated to form the full response text.
Action and metadata events should overwrite past data and do not need concatenation.

If no conversation with this ID exists for the calling app, `askStream` creates one, and it is live, not a
simulation: its actions run against real systems. To test without acting on real systems, call `initialize`
first with a `simulationContext` whose `defaultActionBehavior` is a `fixedResponse`. The lookup uses the calling
app only, so the ID of a conversation another app created starts a new conversation under the calling app rather
than continuing that one.

If the user question or its answer already exists, they will be reused and will not be updated.
Messages do not allow modification once generated.

A closed conversation (`open` set to false) takes no new questions and returns a 400.

Concurrency Behavior:
- If another API call is made for the same user question while a response is mid-stream, partial answers may be returned.
- The second caller will receive a truncated or partial response depending on where the first stream is in its processing. The first caller's stream will remain unaffected and continue delivering the full response.

Known Limitation:
- The API does not currently expose metadata indicating whether a response or message is incomplete. This will be addressed in a future update.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AskRequest{
        ConversationMessageID: &mavenagigo.EntityIDBase{
            ReferenceID: "message-0",
        },
        UserID: &mavenagigo.EntityIDBase{
            ReferenceID: "user-0",
        },
        Text: mavenagigo.String(
            "How do I reset my password?",
        ),
        Attachments: []*mavenagigo.AttachmentRequest{
            &mavenagigo.AttachmentRequest{
                Type: "image/png",
                Content: []byte("iVBORw0KGgo..."),
            },
        },
        TransientData: map[string]string{
            "userToken": "abcdef123",
            "queryApiKey": "foobar456",
        },
        Timezone: mavenagigo.String(
            "America/New_York",
        ),
    }
client.Conversation.AskStream(
        context.TODO(),
        "conversation-0",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversationID:** `string` — The ID of a new or existing conversation to use as context for the question
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.AskRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.ConnectVoice(ConversationID, request) -> *mavenagigo.ConnectVoiceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>**In development.** Voice calls are an early release. The protocols, limits and
behavior can change before general availability.</Warning>

For how calls work end to end, see [Voice Calls](/docs/api-reference/api-reference/conversation/voice).

Returns a credential that connects one voice call to a conversation. The caller speaks as `userId`, and the
agent answers by voice, in the same conversation that `ask`, `askSync` and `askStream` use.

It checks what `ask` checks. If no conversation with this ID exists for the calling app, `connectVoice` creates
one, as `ask` does. A closed conversation (`open` set to false) returns a 400. Voice and text conversations
stay apart: a call connects only to a new conversation, a conversation with no messages, or a conversation
that already had a call. Any other conversation returns a 400. A conversation with a `users`
audience takes calls only from its members. With a person's own token, `userId` is the person's own ID, as in
`ask`, and the call speaks as them.

Call this endpoint from your server and give `token` and `connectUrl` to the client that carries the audio.
Never send your app secret to a browser.

Connect before `expiresAt`. A token connects one call only. A call that is already connected keeps going
after `expiresAt`. A client that loses its connection asks your server for a new token and connects again.

Each protocol uses the token in its own way:
- **WEBRTC**: `connectUrl` is a WHIP endpoint (RFC 9725). POST your SDP offer to it with
  `Authorization: Bearer <token>` and `Content-Type: application/sdp`. The `201` response holds
  the SDP answer. To hang up, send `DELETE` to the URL in its `Location` header. To get the
  call's transcript and speech events, open a data channel with the label `events` in the offer.
  It carries the server messages of the realtime conversations WebSocket, except audio and marks.
- **WEBSOCKET**: `connectUrl` is a `wss://` URL. Open a WebSocket to it with the token in the
  `token` query parameter, because a browser cannot set headers on a WebSocket. Then send the
  messages of the realtime conversations WebSocket. The token works only once, so a URL that
  a log keeps cannot connect another call.
- **SIP**: `connectUrl` is a SIP URI. Send an INVITE to it with the token in the `X-Maven-Token`
  header.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ConnectVoiceRequest{
        Protocol: mavenagigo.VoiceProtocolWebrtc,
        UserID: &mavenagigo.EntityIDBase{
            ReferenceID: "x",
        },
    }
client.Conversation.ConnectVoice(
        context.TODO(),
        "conversationId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversationID:** `string` — The ID of a new or existing conversation to connect the call to
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.ConnectVoiceRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.Categorize(ConversationID) -> *mavenagigo.CategorizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Set the agent's `categoryIntelligentFieldId` and read that intelligent field's value instead.

Uses an LLM flow to categorize the conversation.

Returns a 400 for new agents and for any agent with a `categoryIntelligentFieldId`. Their conversation categories come only from that intelligent field: read the field's value, or react to it changing with an `EVENT_CREATED` trigger on the `INTELLIGENT_FIELD_VALUE_CHANGED` system event.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Conversation.Categorize(
        context.TODO(),
        "conversationId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversationID:** `string` — The ID of the conversation to categorize
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.CreateFeedback(request) -> *mavenagigo.Feedback</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use the Create events API instead, which records feedback as a user event:
emit a `USER` event with an `eventName` of `BUTTON_CLICKED` for thumbs up/down or
`TEXT_INSERTED` for inserts.

Update feedback or create it if it doesn't exist.

Once the conversation has been deleted, the request can be refused with `409 Conflict`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.FeedbackRequest{
        FeedbackID: &mavenagigo.EntityIDBase{
            ReferenceID: "feedback-0",
        },
        UserID: &mavenagigo.EntityIDBase{
            ReferenceID: "user-0",
        },
        ConversationID: &mavenagigo.EntityIDBase{
            ReferenceID: "conversation-0",
        },
        ConversationMessageID: &mavenagigo.EntityIDBase{
            ReferenceID: "message-1",
        },
        Type: mavenagigo.FeedbackTypeThumbsUp,
        Text: mavenagigo.String(
            "Great answer!",
        ),
    }
client.Conversation.CreateFeedback(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.FeedbackRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.SubmitActionForm(ConversationID, request) -> *mavenagigo.ConversationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Submit a filled out action form.
Action forms can not be submitted more than once, attempting to do so will result in an error.

Additionally, form submission is only allowed when the form is the last message in the conversation.
Forms should be disabled in surface UI if a conversation continues and they remain unsubmitted.

A form cannot be submitted on a closed conversation (`open` set to false): that returns a 400.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.SubmitActionFormRequest{
        ActionFormID: "actionFormId",
        Parameters: map[string]*mavenagigo.ActionFormRequestParamValue{
            "parameters": &mavenagigo.ActionFormRequestParamValue{
                Unknown: map[string]any{
                    "key": "value",
                },
            },
        },
    }
client.Conversation.SubmitActionForm(
        context.TODO(),
        "conversationId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversationID:** `string` — The ID of a conversation the form being submitted belongs to
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.SubmitActionFormRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.AddConversationMetadata(ConversationID, request) -> map[string]string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaced by `updateConversationMetadata`.

Adds metadata to an existing conversation. If a metadata field already exists, it will be overwritten.

When a metadata size limit is enforced for the agent, each entry may be at most 8,192 bytes by default, counting the key and value together, plus one byte, in UTF-8. A larger entry returns a 400 that names the key.

A closed conversation (`open` set to false) takes no new metadata and returns a 400.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := map[string]string{
        "string": "string",
    }
client.Conversation.AddConversationMetadata(
        context.TODO(),
        "conversationId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversationID:** `string` — The ID of a conversation the metadata being added belongs to
    
</dd>
</dl>

<dl>
<dd>

**request:** `map[string]string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.UpdateConversationMetadata(ConversationID, request) -> *mavenagigo.ConversationMetadata</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update metadata supplied by the calling application for an existing conversation.
Does not modify metadata saved by other apps.

The values are saved under the calling app, whichever app the conversation belongs to. For
example, a custom capability's writes go under the agent's default app. Read them back from
`allMetadata` of `get`, keyed by that app's ID. A Charter's conversation metadata rule reads
every app's metadata merged, and the conversation's own app wins when two apps set one key.

If a metadata field already exists for the calling app, it will be overwritten.
If it does not exist, it will be added. Will not remove metadata fields.

Returns all metadata saved by any app on the conversation.

A closed conversation (`open` set to false) takes no new metadata and returns a 400.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.UpdateMetadataRequest{
        AppID: mavenagigo.String(
            "conversation-owning-app",
        ),
        Values: map[string]string{
            "key": "newValue",
        },
    }
client.Conversation.UpdateConversationMetadata(
        context.TODO(),
        "conversation-0",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversationID:** `string` — The ID of the conversation to modify metadata for
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.UpdateMetadataRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.Search(request) -> *mavenagigo.ConversationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search conversations. A result is a preview: it has the conversation's analysis but no
messages, so it does not show what the agent said or which knowledge and actions it used.
Before you say why the agent answered as it did, or suggest how to fix the agent, read each
conversation you draw on with `conversation.get`.

Simulations, such as conversations from the Simulator or a scenario run, are left out unless
`filter.simulationFilter` is `SIMULATIONS` or `ALL`.

To count conversations or follow a trend, use `analytics.getConversationTable` or
`analytics.getConversationChart`. They return only the numbers. Search returns each
conversation with its analysis and intelligent field values, so one page of 25 can be more
than 50,000 characters.

Pagination is limited to the first 10,000 matching conversations: `(page + 1) * size` must
not exceed 10,000, and a request beyond that is rejected with a 400. To read past the
10,000th result, use `searchCursor`.

`searchCursor` orders results by creation time and has no `sort` field. Its defaults differ
from `search` in two ways:
- Without `sort`, `search` returns the oldest conversations first. `searchCursor` returns the
  newest first unless `sortDesc` is `false`.
- Without a `filter`, `search` returns conversations of every `billable` value.
  `searchCursor` leaves out `INELIGIBLE` ones unless `filter.billable` includes it; a `resolutionStatus` filter replaces that default.

<Note>**Required permission:** `read:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ConversationsSearchRequest{}
client.Conversation.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ConversationsSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.SearchCursor(request) -> *mavenagigo.ConversationsCursorSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search conversations using cursor pagination, which can read past the 10,000th result that
`search` cannot reach.

Results are ordered by conversation creation time. Start with no `cursor`, then pass each
response's `nextCursor` back unchanged until the response omits it. Keep every other field
identical for the whole traversal — changing the filter, size, or sort direction mid-way is
rejected rather than silently restarting you at the beginning.

If the server changes how it matches special characters in your tags, it rejects the
cursor with HTTP 400. Restart the search without the cursor.

`nextCursor` is the only reliable end-of-results signal. Do not stop early because a page
came back with fewer conversations than you asked for: that happens legitimately, and more
pages may still remain.

<Note>**Required permission:** `read:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ConversationsCursorSearchRequest{}
client.Conversation.SearchCursor(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ConversationsCursorSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.Export(request) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Export conversations to a CSV file.

This will output a summary of each conversation that matches the supplied filter. Only the first 10,000 matching conversations can be exported: `(page + 1) * size` must not exceed 10,000, and a request beyond that is rejected with a 400.

For most use cases it is recommended to use the `search` API instead and convert the JSON response to your desired format.
The CSV format may change over time and should not be relied upon by code consumers.

<Note>**Required permission:** `read:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ConversationsSearchRequest{}
client.Conversation.Export(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ConversationsSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Conversation.DeliverMessage(request) -> *mavenagigo.DeliverMessageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deliver a message to a user or conversation.

Send `content` with `contentType: message` to deliver a message as written, or `contentType: ask`
to have the agent take a `WELCOME` or `PROACTIVE` turn and deliver its reply. Either way the app
that owns the conversation receives the message through its `handleMessage` hook, except on a live
voice call that takes messages (see below).

A closed conversation (`open` set to false) takes no new messages and returns a 400.

To reach a user rather than a known conversation, send `type: user`. The message goes to one of that
user's open conversations, chosen as described on `appIds`. The response's `conversationId` names the
conversation it went to.

<Warning>
Currently, messages can only be successfully delivered to conversations with the `ASYNC` capability, or
queued for a live voice call as described below.
Delivering to a user only reaches a conversation that already exists, unless `openConversation` is set
and one of the apps in `appIds` opens a new one.
</Warning>

<Note>
In development. On a live voice call connected with `connectVoice` that takes messages, an
`EXTERNAL_SYSTEM` message, a `HUMAN_AGENT` message or a `PROACTIVE` ask goes to the call and the response's
`status` is `QUEUED`. No `handleMessage` hook is called and no agent turn runs: the call's voice agent
learns an `EXTERNAL_SYSTEM` message, and passes a `HUMAN_AGENT` message on to the caller or acts on the ask
at its next natural moment. A delivery of the same `conversationMessageId` again is queued again only if
the call refused it or ended before it was taken. Otherwise a repeated message changes nothing: its `status`
is `QUEUED` until a call takes or fails it, and `DELIVERED` after a call took it. A repeated ask the call
took runs no agent turn.
</Note>

<Warning>
Retrying a delivery is not supported. Sending the same `conversationMessageId` again saves the message, or an
`ask`'s reply, only once in a conversation, but calls the app's `handleMessage` hook again each time. With
`type: user`, a repeat can also go to a different conversation if the user's conversations changed in between,
so the message is saved and delivered twice.
</Warning>

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.DeliverMessageRequest{
        Conversation: &mavenagigo.DeliverConversationMessageRequest{
            ConversationID: &mavenagigo.EntityIDWithoutAgent{
                Type: mavenagigo.EntityTypeConversation,
                AppID: "chat-app",
                ReferenceID: "conversation-0",
            },
            Content: &mavenagigo.DeliverContent{
                Message: &mavenagigo.ConversationMessageRequest{
                    ConversationMessageID: &mavenagigo.EntityIDBase{
                        ReferenceID: "message-0",
                    },
                    UserID: &mavenagigo.EntityIDBase{
                        ReferenceID: "human-agent-0",
                    },
                    Text: "Hi, I'm Priya. I can help with your refund.",
                    UserMessageType: mavenagigo.UserConversationMessageTypeHumanAgent,
                },
            },
        },
    }
client.Conversation.DeliverMessage(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.DeliverMessageRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customers
<details><summary><code>client.Customers.Search(request) -> *mavenagigo.CustomersSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search customers of an agent.

Pagination is limited to the first 10,000 matching customers: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CustomersSearchRequest{}
client.Customers.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.CustomersSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Customers.CreateOrUpdate(request) -> *mavenagigo.CustomerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a customer of an agent or create it if it doesn't exist. In case of an update, fields not provided (e.g., description, status) will be preserved.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CustomerRequest{
        CustomerID: &mavenagigo.EntityIDBase{
            ReferenceID: "acme",
        },
        Name: "Acme Corporation",
    }
client.Customers.CreateOrUpdate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.CustomerRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Customers.Get(CustomerReferenceID) -> *mavenagigo.CustomerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a customer by its supplied ID

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CustomerGetRequest{}
client.Customers.Get(
        context.TODO(),
        "acme",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**customerReferenceID:** `string` — The reference ID of the customer to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the customer to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Customers.Patch(CustomerReferenceID, request) -> *mavenagigo.CustomerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable customer fields

The `appId` field can be provided to update a customer owned by a different app.
All other fields will overwrite the existing value on the customer only if provided.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CustomerPatchRequest{}
client.Customers.Patch(
        context.TODO(),
        "customerReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**customerReferenceID:** `string` — The reference ID of the customer to update. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.CustomerPatchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Events
<details><summary><code>client.Events.Create(request) -> *mavenagigo.EventResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new event. Events are immutable, so a create that reuses the `referenceId` of an
existing event in the same app is rejected with a 409 and leaves that event unchanged.

Once a conversation has been deleted, an event that references it, or one of its messages,
can be refused with a `409 Conflict`.

Keep the event's `id.referenceId` to 191 characters or fewer. A longer one can make the
event's ID too long to store, and the create is then rejected with a 400.

<Note>**Required permission:** `ask:agent`. An event with `executionMode: SIMULATION` also needs `create:simulations`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.EventRequest{
        UserEvent: &mavenagigo.NovelUserEvent{
            ID: &mavenagigo.EntityIDBase{
                ReferenceID: "x",
            },
            EventName: mavenagigo.UserEventNameButtonClicked,
            UserInfo: &mavenagigo.EventUserInfoBase{
                ID: &mavenagigo.EntityIDBase{
                    ReferenceID: "x",
                },
            },
        },
    }
client.Events.Create(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.EventRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Events.Search(request) -> *mavenagigo.EventsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search events.

Called without an agent (an empty `X-Agent-Id`), it searches the organization's own events
instead: those that belong to the organization and to none of its agents, never its agents'
events. Filters that only user or agent events can match (`userEventNames`, `agentUserIds`,
`legacyFeedbackTypes`, `hasEventText: true`) match none of them. `references` may name only
the organization's agents, by the IDs the agents API returns, and finds the events that
reference them, such as an agent's `AGENT_CREATED`. Any other reference is rejected with a
400.

Pagination is limited to the first 10,000 matching events: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:events`. Called without an agent (an empty `X-Agent-Id`), it needs `read:organization` instead.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.EventsSearchRequest{}
client.Events.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.EventsSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Events.Get(EventID) -> *mavenagigo.EventResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of a specific Event item by its ID.

Called without an agent (an empty `X-Agent-Id`), it gets one of the organization's own events
instead, never one of its agents' events.

<Note>**Required permission:** `read:events`. Called without an agent (an empty `X-Agent-Id`), it needs `read:organization` instead.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.EventGetRequest{
        AppID: "appId",
    }
client.Events.Get(
        context.TODO(),
        "eventId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**eventID:** `string` — The ID of the Event to get.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `string` — The App ID of the Event to retrieve
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Events.Export(request) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Export events to a CSV file.

This will output a summary of each event that matches the supplied filter. Only the first 10,000 matching events can be exported: `(page + 1) * size` must not exceed 10,000, and a request beyond that is rejected with a 400. For most use cases it is recommended to use the search API instead and convert the JSON response to your desired format. The CSV format may change over time and should not be relied upon by code consumers. The CSV's `createdBy` column is the display name of the user the event is about, not the event's `createdBy`, which names who recorded it.

<Note>**Required permission:** `read:events`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.EventsSearchRequest{}
client.Events.Export(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.EventsSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Functions
<details><summary><code>client.Functions.CreateOrUpdate(request) -> *mavenagigo.FunctionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create or update a function in the app named by `functionId.appId`. The `X-Organization-Id`
organization must be the app's owning organization. A new function has no versions until one
is created.

So the app can't be one you only installed, or one that calls on your behalf, such as the
Maven MCP server's own app `mcp`: naming one returns 404. Put an agent's functions in its
own app, which `apps.search` lists and whose ID usually ends in `-default`.

The call is idempotent: a function with this ID is returned unchanged, and a request naming a
different `functionType` than the function's is a 409. When no function has this ID,
including when one with this ID was deleted, a new function is created with no versions and
no published version. Reusing a deleted function's ID keeps its `functionType`: a request
naming another type is a 409.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.FunctionRequest{
        FunctionID: &mavenagigo.EntityIDWithoutAgent{
            ReferenceID: "get-balance",
            Type: mavenagigo.EntityTypeFunction,
            AppID: "my-billing-system",
        },
        FunctionType: mavenagigo.FunctionTypeAction,
    }
client.Functions.CreateOrUpdate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.FunctionRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Functions.Get(FunctionReferenceID) -> *mavenagigo.FunctionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a function by its reference ID. A deleted function returns 404. Only the app's owning
organization, named by `X-Organization-Id`, can read it; any other organization gets 404,
including one that has the app installed.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.FunctionGetRequest{
        AppID: mavenagigo.String(
            "my-billing-system",
        ),
    }
client.Functions.Get(
        context.TODO(),
        "get-balance",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**functionReferenceID:** `string` — The reference ID of the function to get.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the function to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Functions.Patch(FunctionReferenceID, request) -> *mavenagigo.FunctionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Set a function's status to ACTIVE or INACTIVE. An INACTIVE function can still be read, and
capabilities pinned to its versions keep running them, but no version can be created or
published for it until it is ACTIVE again. DELETED is rejected; use `delete` instead.

A function that a capability still uses can't be made INACTIVE, and the request is rejected
with 409. The `X-Organization-Id` organization must be the app's owning organization.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.FunctionPatchRequest{
        AppID: mavenagigo.String(
            "my-billing-system",
        ),
        Status: mavenagigo.FunctionStatusActive.Ptr(),
    }
client.Functions.Patch(
        context.TODO(),
        "get-balance",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**functionReferenceID:** `string` — The reference ID of the function to update.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the function to update. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*mavenagigo.FunctionStatus` 

The function's new status, ACTIVE or INACTIVE. Omit to leave it unchanged. DELETED is
rejected; use `delete` instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Functions.Delete(FunctionReferenceID) -> *mavenagigo.FunctionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a function and return it as it was before the delete. Afterwards `get` returns 404
for its ID, search leaves it out, and deleting it again returns 404. `createOrUpdate` with
its ID creates a new function that shares none of its versions. Capabilities pinned to its
versions keep running them. A function that a capability still uses can't be deleted, and
the request is rejected with 409. The `X-Organization-Id` organization must be the app's
owning organization.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.FunctionDeleteRequest{
        AppID: mavenagigo.String(
            "my-billing-system",
        ),
    }
client.Functions.Delete(
        context.TODO(),
        "get-balance",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**functionReferenceID:** `string` — The reference ID of the function to delete.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the function to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Functions.Search(request) -> *mavenagigo.FunctionsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the functions belonging to an app, newest first by default. Only ACTIVE functions
are returned unless `statuses` says otherwise, and deleted functions are never returned.
Only the app's owning organization, named by `X-Organization-Id`, can search them; any
other organization gets 404.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.FunctionsSearchRequest{
        AppID: mavenagigo.String(
            "my-billing-system",
        ),
    }
client.Functions.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.FunctionsSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Functions.CreateVersion(FunctionReferenceID, request) -> *mavenagigo.FunctionVersionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deploy a new immutable version from the code and parameters given. A function's first version
is published; later versions are drafts until `publish` selects one. A deleted function
returns 404, and an INACTIVE one returns 400. The `X-Organization-Id` organization must be
the app's owning organization.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.FunctionVersionRequest{
        AppID: mavenagigo.String(
            "my-billing-system",
        ),
        Code: "export default async ({params}) => ({balance: 42, accountId: params.accountId})",
        Parameters: map[string]mavenagigo.FunctionParameterType{
            "accountId": mavenagigo.FunctionParameterTypeString,
        },
    }
client.Functions.CreateVersion(
        context.TODO(),
        "get-balance",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**functionReferenceID:** `string` — The reference ID of the function to add a version to.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the function. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**code:** `string` 

The function's source code, a JavaScript or TypeScript module. Maven calls its default
export with one object: `params` holds the values for the function's parameters,
`settings` holds the installation settings of the function's app on the agent, and
`context` holds `organizationId`, `agentId` and what the capability runs in, such as
the conversation. The value the default export returns is the function's result.
See [Writing the code](/docs/documentation/app-development/custom-capabilities#writing-the-code).
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*mavenagigo.FunctionParameterType` — The function's input parameters, keyed by name, each with its JSON type.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Functions.GetVersion(FunctionReferenceID, VersionReferenceID) -> *mavenagigo.FunctionVersionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a version, including its code, drafts included. A deleted function's versions are not
reachable here and return 404. Only the app's owning organization, named by
`X-Organization-Id`, can read it; any other organization gets 404.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.FunctionVersionGetRequest{
        AppID: mavenagigo.String(
            "my-billing-system",
        ),
    }
client.Functions.GetVersion(
        context.TODO(),
        "get-balance",
        "functionversion_k3x9q2m7p1v8w4z6",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**functionReferenceID:** `string` — The reference ID of the function.
    
</dd>
</dl>

<dl>
<dd>

**versionReferenceID:** `string` — The reference ID of the version to get.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the function. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Functions.SearchVersions(FunctionReferenceID, request) -> *mavenagigo.FunctionVersionsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List a function's versions without their code, newest first by default, drafts included. A
deleted function returns 404. Only the app's owning organization, named by
`X-Organization-Id`, can list them; any other organization gets 404.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.FunctionVersionsSearchRequest{
        AppID: mavenagigo.String(
            "my-billing-system",
        ),
    }
client.Functions.SearchVersions(
        context.TODO(),
        "get-balance",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**functionReferenceID:** `string` — The reference ID of the function whose versions to list.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.FunctionVersionsSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Functions.Publish(FunctionReferenceID, request) -> *mavenagigo.FunctionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Release a version and make it the function's published version, which new
installations use. Capabilities keep running the version they are pinned to. A deleted
function returns 404, and an INACTIVE one returns 400. The `X-Organization-Id` organization
must be the app's owning organization.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.PublishFunctionRequest{
        AppID: mavenagigo.String(
            "my-billing-system",
        ),
        VersionID: &mavenagigo.EntityIDWithoutAgent{
            ReferenceID: "functionversion_k3x9q2m7p1v8w4z6",
            Type: mavenagigo.EntityTypeFunctionVersion,
            AppID: "my-billing-system",
        },
    }
client.Functions.Publish(
        context.TODO(),
        "get-balance",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**functionReferenceID:** `string` — The reference ID of the function to publish.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.PublishFunctionRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Functions.Execute(FunctionReferenceID, request) -> *mavenagigo.ExecuteFunctionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Invoke a version with caller-supplied parameters, so a draft can be exercised before it is
published. Only the app's owning organization, named by `X-Organization-Id`, can execute it;
any other organization gets 404, including one that has the app installed. The app must be
installed on the `X-Agent-Id` agent, which is required, and the run uses that installation's
settings; otherwise the request returns 404. A preinstalled app runs with empty settings on
an agent where it has no installation. A deleted function returns 404, though capabilities
pinned to its versions keep running them, and a version that is not deployed returns 400. A
parameter the version does not declare, or a value whose JSON type differs from the declared
one, returns 400 before the function runs. An error thrown by the function's own code is
returned with status ERROR and its message in `errorMessage`.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ExecuteFunctionRequest{
        AppID: mavenagigo.String(
            "my-billing-system",
        ),
        Parameters: map[string]any{
            "accountId": "acct_123",
        },
        Context: map[string]any{
            "conversationId": "conversation_123",
        },
    }
client.Functions.Execute(
        context.TODO(),
        "get-balance",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**functionReferenceID:** `string` — The reference ID of the function to execute.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.ExecuteFunctionRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Inbox
<details><summary><code>client.Inbox.Search(request) -> *mavenagigo.InboxSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a paginated list of inbox items for an agent.

Pagination is limited to the first 10,000 matching inbox items: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:agents`. A search whose results include a Duplicate Documents item also needs `read:documents`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.InboxSearchRequest{}
client.Inbox.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.InboxSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Inbox.CreateOrUpdate(request) -> *mavenagigo.InboxItem</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an inbox item or create it if it doesn't exist.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.InboxItemCreateRequest{
        InboxItemID: &mavenagigo.EntityIDBase{
            ReferenceID: "todo-item-1",
        },
        Status: mavenagigo.InboxItemStatusOpen,
        Severity: mavenagigo.InboxItemSeverityHigh,
        Title: "Todo Item",
        Description: mavenagigo.String(
            "This is the first todo item.",
        ),
        Metadata: map[string]string{
            "key": "value",
        },
        ExternalURL: mavenagigo.String(
            "todo.com",
        ),
        References: []*mavenagigo.ScopedEntity{
            &mavenagigo.ScopedEntity{
                EntityID: &mavenagigo.EntityID{
                    Type: mavenagigo.EntityTypeConversationMessage,
                    AppID: "app1",
                    ReferenceID: "msgRef1201",
                    OrganizationID: "acme",
                    AgentID: "support",
                },
                ScopeEntityID: &mavenagigo.EntityID{
                    Type: mavenagigo.EntityTypeConversation,
                    AppID: "app1",
                    ReferenceID: "ref1200",
                    OrganizationID: "acme",
                    AgentID: "support",
                },
            },
        },
    }
client.Inbox.CreateOrUpdate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.InboxItemCreateRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Inbox.Patch(InboxItemID, request) -> *mavenagigo.InboxItem</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable inbox item fields. Only supported for custom inbox items.

The `appId` field can be provided to update a inbox item owned by a different app.
All other fields will overwrite the existing value on the inbox item only if provided.

When the person finishes one of a custom item's `fixes`, set `status` to `USER_RESOLVED`.

<Note>**Required permission:** `edit:agents`. Patching a Duplicate Documents item also needs `read:documents`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.InboxItemPatchRequest{
        Status: mavenagigo.InboxItemStatusOpen.Ptr(),
        Metadata: map[string]string{
            "key": "value",
        },
    }
client.Inbox.Patch(
        context.TODO(),
        "custom-item-1",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**inboxItemID:** `string` — The ID of the inbox item to patch
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the inbox item to patch. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*mavenagigo.InboxItemStatus` — Status of the inbox item.
    
</dd>
</dl>

<dl>
<dd>

**severity:** `*mavenagigo.InboxItemSeverity` — Severity of the inbox item.
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `map[string]string` 

Set of 16 key-value pairs that can be attached to an object. This can be useful for storing
additional information about the object in a structured format, and querying for objects
via API or the dashboard.

Keys are strings with a maximum length of 64 characters. Values are strings with a maximum
length of 512 characters.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Inbox.ApplyTags(InboxItemID, request) -> *mavenagigo.InboxItem</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update inbox item tag fields. All tags provided will overwrite the existing tags on the inbox item.

<Note>**Required permission:** `edit:agents`. Updating tags on a Missing Knowledge or Duplicate Documents item also needs `read:agents`, and on a Duplicate Documents item `read:documents` too.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.InboxItemApplyTagsRequest{
        Tags: []string{
            "tag1",
            "tag2",
        },
    }
client.Inbox.ApplyTags(
        context.TODO(),
        "custom-item-1",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**inboxItemID:** `string` — The ID of the inbox item to add tags to.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of a custom inbox item to patch tags for. For server-managed inbox items such as Missing Knowledge and Duplicate Documents, the appId field is not required and will be ignored.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `[]string` — A set of tags associated with the inbox item that are used for filtering.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Inbox.Get(InboxItemID) -> *mavenagigo.InboxItem</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of a specific inbox item by its ID.

<Note>**Required permission:** `read:agents`. Getting a Duplicate Documents item also needs `read:documents`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.InboxItemRequest{
        AppID: "appId",
    }
client.Inbox.Get(
        context.TODO(),
        "inboxItemId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**inboxItemID:** `string` — The ID of the inbox item to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `string` — The App ID of the inbox item to retrieve
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Inbox.GetFix(InboxItemFixID) -> *mavenagigo.InboxItemFix</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a suggested fix. Includes document information if the fix is a Missing Knowledge suggestion.

<Note>**Required permission:** `read:agents`. Getting a Duplicate Documents fix also needs `read:documents`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.InboxItemFixRequest{
        AppID: "appId",
    }
client.Inbox.GetFix(
        context.TODO(),
        "inboxItemFixId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**inboxItemFixID:** `string` — Unique identifier for the inbox fix.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `string` — The App ID of the inbox item fix to retrieve
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Inbox.ApplyFixes(InboxItemID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Apply a list of fixes belonging to an inbox item.

<Note>**Required permission:** `edit:agents`. Applying fixes also needs `read:agents`. A Missing Knowledge fix also needs `create:documents`, and a Duplicate Documents fix also needs `read:documents`, `edit:documents` and `create:documents`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ApplyFixesRequest{
        AppID: "appId",
        FixReferenceIDs: []string{
            "fixReferenceIds",
            "fixReferenceIds",
        },
    }
client.Inbox.ApplyFixes(
        context.TODO(),
        "inboxItemId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**inboxItemID:** `string` — Unique identifier for the inbox item.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.ApplyFixesRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Inbox.Ignore(InboxItemID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Ignore a specific inbox item by its ID.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.InboxItemIgnoreRequest{
        AppID: "appId",
    }
client.Inbox.Ignore(
        context.TODO(),
        "inboxItemId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**inboxItemID:** `string` — Unique identifier for the inbox item.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `string` — The App ID of the inbox item fix to ignore
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Integrations
<details><summary><code>client.Integrations.Update(OrganizationID, IntegrationID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an integration.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.UpdateIntegrationRequest{}
client.Integrations.Update(
        context.TODO(),
        "organizationId",
        "integrationId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**integrationID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.UpdateIntegrationRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## IntelligentFields
<details><summary><code>client.IntelligentFields.CreateOrUpdate(request) -> *mavenagigo.IntelligentFieldResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new intelligent field, or replace it if one already exists with the same
`fieldId.referenceId`. Intelligent fields hold LLM-generated values computed for
entities such as conversations.

To list an agent's fields, or read one, use the capabilities `searchCapabilities` and
`getCapability` endpoints with capability type `INTELLIGENT_FIELD`.

New fields are created with `status: INACTIVE` and are not evaluated until activated
with the patch endpoint. A new field created in a `variantId` starts `ACTIVE` instead,
since it is evaluated only once that variant is published and given traffic; it starts
`INACTIVE` while the agent is at its limit of active fields. `definition` is limited
to 5,000 characters.

A replace must keep the field's `validationType`, or it is rejected with reason
`INTELLIGENT_FIELD_TYPE_CHANGED`; one that names a `variantId` keeps the type as that
variant has it. To use a different type, create a new field. A deleted field may be
recreated with any type (for a variant write, one deleted in that variant), but the
values it computed before the delete keep their old type and drop out of analytics for
the new one. A replace may change the field's `name`.

The response is the saved field. Report its `fieldId` to whoever asked for the field: a
charter precondition, a patch, or a later read names the field by that ID.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.IntelligentFieldRequest{
        FieldID: &mavenagigo.EntityIDBase{
            ReferenceID: "ticket-priority",
        },
        Name: "Ticket Priority",
        Description: mavenagigo.String(
            "The priority of the conversation based on urgency",
        ),
        EntityType: mavenagigo.EntityTypeConversation,
        ValidationType: mavenagigo.IntelligentFieldTypeString,
        EnumOptions: []*mavenagigo.EnumOption{
            &mavenagigo.EnumOption{
                Value: "HIGH",
                Label: mavenagigo.String(
                    "High Priority",
                ),
                Description: mavenagigo.String(
                    "The customer is blocked or reports an outage.",
                ),
            },
            &mavenagigo.EnumOption{
                Value: "MEDIUM",
                Label: mavenagigo.String(
                    "Medium Priority",
                ),
            },
            &mavenagigo.EnumOption{
                Value: "LOW",
                Label: mavenagigo.String(
                    "Low Priority",
                ),
            },
        },
        Definition: "The priority of the conversation based on the urgency and importance; draw from the content / messages in the conversation; must be one of HIGH, MEDIUM, or LOW.",
    }
client.IntelligentFields.CreateOrUpdate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.IntelligentFieldRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.IntelligentFields.Get(FieldReferenceID) -> *mavenagigo.IntelligentFieldDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `GET /v1/capabilities/INTELLIGENT_FIELD/{referenceId}`, which reads any
kind of capability the same way. It does not carry `referencingCharters`; search
charters to find the ones that reference a capability.

Get an intelligent field by its supplied ID

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.IntelligentFieldGetRequest{}
client.IntelligentFields.Get(
        context.TODO(),
        "ticket-priority",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**fieldReferenceID:** `string` — The reference ID of the intelligent field to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the intelligent field to get. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**variantReferenceID:** `*string` 

The agent variant reference ID to resolve the intelligent field's version through.
Required on an agent with versioned intelligent fields; a request that omits it there
is rejected with reason `VARIANT_REQUIRED`. Otherwise, if omitted, the agent's only
variant is used, as its snapshot has it. When a variant is named, its staged edits
are included: a field with a staged edit is returned at that edit, a field created in
the variant is returned, and a field deleted in the variant, whether the delete is
staged or already in its snapshot, returns 404.
    
</dd>
</dl>

<dl>
<dd>

**variantAppID:** `*string` — The App ID of the agent variant reference. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.IntelligentFields.Patch(FieldReferenceID, request) -> *mavenagigo.IntelligentFieldResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the mutable properties of an intelligent field. Only the properties present in
the request body are changed.

This is also how a field is activated and deactivated: set `status` to `ACTIVE` to
start evaluating it, or `INACTIVE` to stop. `name`, `entityType`, and `validationType`
cannot be changed after creation.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.IntelligentFieldPatchRequest{
        Definition: mavenagigo.String(
            "The priority of the conversation based on the urgency and importance; draw from the content / messages in the conversation; must be one of HIGH, MEDIUM, or LOW.",
        ),
    }
client.IntelligentFields.Patch(
        context.TODO(),
        "ticket-priority",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**fieldReferenceID:** `string` — The reference ID of the intelligent field to patch.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the intelligent field to update. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**definition:** `*string` — The definition of the intelligent field. This text will be influential in guiding the LLM to produce the desired results. Limited to 5,000 characters.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*mavenagigo.CapabilityStatus` 

The lifecycle state for whether this field is evaluated. Use ACTIVE to start
evaluating the field and INACTIVE to stop.

Each agent has a limit on how many fields may be ACTIVE at once; activating a
field beyond that limit is rejected. A field referenced by an active precondition
cannot be deactivated.
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — A plain text description of the intelligent field.
    
</dd>
</dl>

<dl>
<dd>

**enumOptions:** `[]*mavenagigo.EnumOption` — Updated enum options for fields that constrain the LLM to a finite set. Omit to leave unchanged. The list replaces the existing options: an option left out is removed and is no longer offered to the LLM, while values already computed with it are kept. A field that has options must keep at least one, so an empty list is rejected. An option kept from the existing list must keep its `label`; changing it is rejected.
    
</dd>
</dl>

<dl>
<dd>

**variantID:** `*mavenagigo.EntityIDWithoutAgent` — The agent variant to stage this patch in. Required on an agent with versioned intelligent fields; a patch that omits it there is rejected with reason `VARIANT_REQUIRED`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.IntelligentFields.Delete(FieldReferenceID) -> *mavenagigo.IntelligentFieldResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `DELETE /v1/capabilities/INTELLIGENT_FIELD/{referenceId}`, which
deletes any kind of capability the same way. That endpoint returns no body.

Soft delete an intelligent field. Only INACTIVE fields can be deleted.

Deleted fields are excluded from search results, and getting one by ID returns 404.
Creating a field with the same referenceId as a deleted field reclaims it: the field keeps
its identity and entityType, every other setting comes from the request, and it gets the
status a new field gets.

Deleted fields cannot be modified.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.IntelligentFieldDeleteRequest{}
client.IntelligentFields.Delete(
        context.TODO(),
        "ticket-priority",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**fieldReferenceID:** `string` — The reference ID of the intelligent field to delete.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the intelligent field to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**variantReferenceID:** `*string` — The agent variant to stage the delete in, by reference ID. Required on an agent with versioned intelligent fields; a delete that omits it there is rejected with reason `VARIANT_REQUIRED`.
    
</dd>
</dl>

<dl>
<dd>

**variantAppID:** `*string` — The App ID of the agent variant reference for the intelligent field to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.IntelligentFields.SearchValues(request) -> *mavenagigo.IntelligentFieldValueSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the values that have been computed for intelligent fields, across entities.
Supports filtering by properties of the field, by target entity, and by when the
value was computed.

Values only exist for fields that were ACTIVE when the entity was evaluated, so a
newly activated field returns nothing until evaluation has run.

A field can be evaluated again as a conversation goes on, and every successful evaluation is
returned here, not only the latest. A conversation's `analysis.intelligentFieldValues` shows only the latest
value for each field; use `createdAfter` and `createdBefore` to see how it changed.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.IntelligentFieldValueSearchRequest{
        FieldFilter: &mavenagigo.IntelligentFieldValueFieldFilter{
            FieldIDs: []*mavenagigo.EntityID{
                &mavenagigo.EntityID{
                    ReferenceID: "ticket-priority",
                    AppID: "zendesk",
                    Type: mavenagigo.EntityTypeIntelligentField,
                    OrganizationID: "acme",
                    AgentID: "support",
                },
            },
        },
        EntityFilter: &mavenagigo.IntelligentFieldValueEntityFilter{
            EntityIDs: []*mavenagigo.EntityID{
                &mavenagigo.EntityID{
                    ReferenceID: "conv-123",
                    AppID: "zendesk",
                    Type: mavenagigo.EntityTypeConversation,
                    OrganizationID: "acme",
                    AgentID: "support",
                },
            },
        },
        Page: mavenagigo.Int(
            0,
        ),
        Size: mavenagigo.Int(
            20,
        ),
        Sort: mavenagigo.IntelligentFieldValueSortFieldCreatedAt.Ptr(),
        SortDesc: mavenagigo.Bool(
            true,
        ),
    }
client.IntelligentFields.SearchValues(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.IntelligentFieldValueSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Knowledge
<details><summary><code>client.Knowledge.SearchKnowledgeBases(request) -> *mavenagigo.KnowledgeBasesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search knowledge bases

Pagination is limited to the first 10,000 matching knowledge bases: `(page + 1) * size` must
not exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to
reach later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.KnowledgeBaseSearchRequest{}
client.Knowledge.SearchKnowledgeBases(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.KnowledgeBaseSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.CreateOrUpdateKnowledgeBase(request) -> *mavenagigo.KnowledgeBaseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a knowledge base or create it if it doesn't exist.

Every knowledge base this endpoint creates has type `API`. The request has no type field.

Creating a knowledge base also opens its first version. To load it, add documents with
`createKnowledgeDocument` and then call `finalizeKnowledgeBaseVersion`. Do not call
`createKnowledgeBaseVersion` right after creating the knowledge base: it fails that first
version and opens a second one. Updating an existing knowledge base does not open a version.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.KnowledgeBaseRequest{
        KnowledgeBaseID: &mavenagigo.EntityIDBase{
            ReferenceID: "help-center",
        },
        Name: "Help center",
    }
client.Knowledge.CreateOrUpdateKnowledgeBase(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.KnowledgeBaseRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.GetKnowledgeBase(KnowledgeBaseReferenceID) -> *mavenagigo.KnowledgeBaseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an existing knowledge base by its supplied ID

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.KnowledgeBaseGetRequest{}
client.Knowledge.GetKnowledgeBase(
        context.TODO(),
        "help-center",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledgeBaseReferenceID:** `string` — The reference ID of the knowledge base to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the knowledge base to get. If not provided the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.RefreshKnowledgeBase(KnowledgeBaseReferenceID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Request that a knowledge base refresh itself.

Knowledge bases refresh on a schedule determined by the `refreshFrequency` field.
They can also be refreshed on demand by calling this endpoint.

If the latest version of the knowledge base is still pending or in progress, the request
fails with a 409 Conflict. Wait for that version to finish, or cancel it first.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.KnowledgeBaseRefreshRequest{
        AppID: mavenagigo.String(
            "readme",
        ),
    }
client.Knowledge.RefreshKnowledgeBase(
        context.TODO(),
        "help-center",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledgeBaseReferenceID:** `string` — The reference ID of the knowledge base to refresh. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.KnowledgeBaseRefreshRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.CancelKnowledgeBaseVersion(KnowledgeBaseReferenceID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel an in-progress knowledge base version.

If the knowledge base has a version that is currently being ingested, this cancels the
ingestion workflow and sets the version status to CANCELED.

An app still refreshing that version finds out on its next write to it: adding or
removing a document on a canceled version is rejected rather than succeeding.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CancelKnowledgeBaseVersionRequest{}
client.Knowledge.CancelKnowledgeBaseVersion(
        context.TODO(),
        "knowledgeBaseReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledgeBaseReferenceID:** `string` — The reference ID of the knowledge base to cancel ingestion for. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.CancelKnowledgeBaseVersionRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.RollbackKnowledgeBaseVersion(KnowledgeBaseReferenceID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Rolls the knowledge base back to its previous published version.

<Warning>This endpoint is in development and is not supported on every agent yet. Where it
isn't, it returns 404. It also returns 404 when the knowledge base has no earlier published
version to roll back to.</Warning>

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Knowledge.RollbackKnowledgeBaseVersion(
        context.TODO(),
        "knowledgeBaseReferenceId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledgeBaseReferenceID:** `string` — The reference ID of the knowledge base to roll back. All other entity ID fields are inferred from the request.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.PatchKnowledgeBase(KnowledgeBaseReferenceID, request) -> *mavenagigo.KnowledgeBaseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable knowledge base fields

The `appId` field can be provided to update a knowledge base owned by a different app.
All other fields will overwrite the existing value on the knowledge base only if provided.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.KnowledgeBasePatchRequest{
        Name: mavenagigo.String(
            "Updated Help Center",
        ),
        Tags: []string{
            "tag1",
            "tag2",
            "tag3",
        },
        SegmentID: &mavenagigo.EntityID{
            ReferenceID: "premium-users",
            AppID: "readme",
            OrganizationID: "acme",
            AgentID: "support",
            Type: mavenagigo.EntityTypeSegment,
        },
    }
client.Knowledge.PatchKnowledgeBase(
        context.TODO(),
        "help-center",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledgeBaseReferenceID:** `string` — The reference ID of the knowledge base to patch.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the knowledge base to patch. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — The name of the knowledge base.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `[]string` 

Deprecated. Superseded by charters, which determine when knowledge bases and actions apply. Has no effect for agents using charters.

The tags of the knowledge base.
    
</dd>
</dl>

<dl>
<dd>

**llmInclusionStatus:** `*mavenagigo.LlmInclusionStatus` 

Determines whether documents in the knowledge base are sent to the LLM as part of a conversation. Note that at this time knowledge bases can not be set to `ALWAYS`.

For agents using charters, the knowledge base is searched only when a matched charter references it. `NEVER` still excludes it.
    
</dd>
</dl>

<dl>
<dd>

**precondition:** `*mavenagigo.Precondition` 

Deprecated. Superseded by charters, which determine when knowledge bases and actions apply. Has no effect for agents using charters.

The preconditions that must be met for a knowledge base to be relevant to a conversation.
A null value will remove the precondition from the knowledge base, it will be available on all conversations.
    
</dd>
</dl>

<dl>
<dd>

**segmentID:** `*mavenagigo.EntityID` 

Deprecated. Superseded by charters, which determine when knowledge bases and actions apply. Has no effect for agents using charters.

The ID of a segment that must be matched for the knowledge base to be relevant to a conversation.
A null value will remove the segment from the knowledge base, it will be available on all conversations.
    
</dd>
</dl>

<dl>
<dd>

**segmentIDs:** `[]*mavenagigo.EntityID` 

Deprecated. Superseded by charters, which determine when knowledge bases and actions apply. Has no effect for agents using charters.

The IDs of segments that should be matched (under an OR clause) for the knowledge base to be relevant
to a conversation. An empty list will remove segments from the knowledge base, it will be available on
all conversations.
    
</dd>
</dl>

<dl>
<dd>

**refreshFrequency:** `*mavenagigo.KnowledgeBaseRefreshFrequency` — How often the knowledge base should be refreshed.
    
</dd>
</dl>

<dl>
<dd>

**functionBindings:** `*mavenagigo.KnowledgeBaseFunctionBindings` 

The Function versions that sync this knowledge base. A null value unbinds it, so the
app's own handler syncs it again. Then call `refreshKnowledgeBase` to start a sync. See
[Syncing a knowledge base](/docs/api-reference/api-reference/apps/functions#syncing-a-knowledge-base).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.CreateKnowledgeBaseVersion(KnowledgeBaseReferenceID, request) -> *mavenagigo.KnowledgeBaseVersion</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new knowledge base version.
The knowledge base is looked up under the calling app, so these calls can't reach a knowledge base another app created.

If an existing version is in progress, then that version will be finalized in an error state.

A new knowledge base already has an open first version from `createOrUpdateKnowledgeBase`.
Add the first documents to that version and finalize it. Call this endpoint for later
refreshes. Calling it right after creating the knowledge base leaves the first version `FAILED`.

If another version create for the same knowledge base is still in progress, this request may
return 503 with a `Retry-After` header. Nothing is changed in that case, so it is safe to retry.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.KnowledgeBaseVersionRequest{
        Type: mavenagigo.KnowledgeBaseVersionTypeFull,
    }
client.Knowledge.CreateKnowledgeBaseVersion(
        context.TODO(),
        "help-center",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledgeBaseReferenceID:** `string` — The reference ID of the knowledge base to create a version for. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.KnowledgeBaseVersionRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.FinalizeKnowledgeBaseVersion(KnowledgeBaseReferenceID, request) -> *mavenagigo.KnowledgeBaseVersion</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finalize the latest knowledge base version. Required to indicate the version is complete. Will throw an exception if the latest version is not in progress.
The knowledge base is looked up under the calling app, so these calls can't reach a knowledge base another app created.

A `FULL` version starts empty and replaces the live documents. Finalizing a `FULL` version
with status `SUCCEEDED` (the default when `status` is omitted) succeeds even if no
documents were added to it, and once it is processed the knowledge base has no documents.
A `PARTIAL` version starts from the live version's documents, so finalizing it keeps the
documents it didn't change.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.FinalizeKnowledgeBaseVersionRequest{
        VersionID: &mavenagigo.EntityIDWithoutAgent{
            Type: mavenagigo.EntityTypeKnowledgeBaseVersion,
            ReferenceID: "versionId",
            AppID: "maven",
        },
        Status: mavenagigo.KnowledgeBaseVersionFinalizeStatusSucceeded.Ptr(),
    }
client.Knowledge.FinalizeKnowledgeBaseVersion(
        context.TODO(),
        "help-center",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledgeBaseReferenceID:** `string` — The reference ID of the knowledge base to finalize a version for. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.FinalizeKnowledgeBaseVersionRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.UpdateKnowledgeBaseVersionProgress(KnowledgeBaseReferenceID, request) -> *mavenagigo.KnowledgeBaseVersion</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Report refresh progress for an in-progress knowledge base version.

Progress is advisory and shown to users while a refresh runs. Each call replaces the
version's entire progress state - no history is kept, only the most recent value is
retained. Will throw an exception if the target version is not in progress.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.KnowledgeBaseVersionProgressRequest{
        VersionID: &mavenagigo.EntityIDWithoutAgent{
            Type: mavenagigo.EntityTypeKnowledgeBaseVersion,
            ReferenceID: "versionId",
            AppID: "maven",
        },
        Progress: &mavenagigo.KnowledgeBaseVersionProgress{
            Message: "Fetching articles from the help center",
            CompletedCount: mavenagigo.Int64(
                120,
            ),
            TotalCount: mavenagigo.Int64(
                500,
            ),
        },
    }
client.Knowledge.UpdateKnowledgeBaseVersionProgress(
        context.TODO(),
        "help-center",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledgeBaseReferenceID:** `string` — The reference ID of the knowledge base to report progress for. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.KnowledgeBaseVersionProgressRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.ListKnowledgeBaseVersions(KnowledgeBaseReferenceID) -> *mavenagigo.KnowledgeBaseVersionsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all active versions for a knowledge base. Returns the most recent versions first.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.KnowledgeBaseVersionsListRequest{}
client.Knowledge.ListKnowledgeBaseVersions(
        context.TODO(),
        "knowledgeBaseReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledgeBaseReferenceID:** `string` — The reference ID of the knowledge base to list versions for. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the knowledge base. If not provided the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.SearchKnowledgeDocuments(request) -> *mavenagigo.KnowledgeDocumentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search knowledge documents

Pagination is limited to the first 10,000 matching knowledge documents: `(page + 1) * size`
must not exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter
to reach later results.

<Note>**Required permission:** `read:documents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.KnowledgeDocumentSearchRequest{}
client.Knowledge.SearchKnowledgeDocuments(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.KnowledgeDocumentSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.FindRelevantKnowledgeDocuments(request) -> *mavenagigo.RelevantKnowledgeDocumentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Find the knowledge documents most relevant to a query, such as a user's question.

This runs the similarity search the agent uses to find knowledge when it answers a
question. The query is compared by meaning with each passage of the agent's documents, so a
question in a user's own words finds the document that answers it, even when they share few
words. Each document is ranked by its best-matching passage, best match first. Use
`searchKnowledgeDocuments` to list or filter documents by their fields instead.

The search covers the active knowledge bases that have finished processing, or only the
ones named in `knowledgeBaseIds`. It leaves out documents excluded from the agent's
knowledge, documents narrowed to `relevantEntities`, and documents whose passages are
near-duplicates of a better match, as the agent does when it answers.

The search has no conversation, so it does not choose knowledge bases by conversation tags,
segments or charters, as an answer can. It searches knowledge bases that have tags too,
which an answer for a conversation with no tags leaves out. Pinned documents are ranked
with the others and must match the query to be returned, while an answer always includes
them. The results can therefore differ from the documents an answer uses.

<Note>**Required permission:** `read:documents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.RelevantKnowledgeDocumentsRequest{
        Query: "x",
    }
client.Knowledge.FindRelevantKnowledgeDocuments(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.RelevantKnowledgeDocumentsRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.CreateKnowledgeDocument(KnowledgeBaseReferenceID, request) -> *mavenagigo.KnowledgeDocumentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create or update a knowledge document. Requires an existing knowledge base with an in progress version.
Will throw an exception if the latest version is not in progress.
The knowledge base is looked up under the calling app, so these calls can't reach a knowledge base another app created.

<Tip>
This API maintains document version history. If for the same reference ID none of the `title`, `text`, `sourceUrl`, `metadata` fields
have changed, a new document version will not be created. The existing version will be reused.
</Tip>

<Note>**Required permission:** `create:documents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.KnowledgeDocumentRequest{
        KnowledgeDocumentID: &mavenagigo.EntityIDBase{
            ReferenceID: "getting-started",
        },
        VersionID: &mavenagigo.EntityIDWithoutAgent{
            Type: mavenagigo.EntityTypeKnowledgeBaseVersion,
            ReferenceID: "versionId",
            AppID: "maven",
        },
        ContentType: mavenagigo.KnowledgeDocumentContentTypeMarkdown,
        Content: mavenagigo.String(
            "## Getting started\nThis is a getting started guide for the help center.",
        ),
        Title: "Getting started",
        Metadata: map[string]*mavenagigo.KnowledgeDocumentMetadataValue{
            "category": &mavenagigo.KnowledgeDocumentMetadataValue{
                String: "getting-started",
            },
        },
    }
client.Knowledge.CreateKnowledgeDocument(
        context.TODO(),
        "help-center",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledgeBaseReferenceID:** `string` — The reference ID of the knowledge base to create a document for. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.KnowledgeDocumentRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.DeleteKnowledgeDocument(KnowledgeBaseReferenceID, KnowledgeDocumentReferenceID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete knowledge document from a specific version.
Requires an existing knowledge base with an in progress version of type PARTIAL. Will throw an exception if the version is not in progress.
The knowledge base is looked up under the calling app, so these calls can't reach a knowledge base another app created.

<Note>**Required permission:** `delete:documents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.KnowledgeDeleteRequest{
        VersionID: &mavenagigo.EntityIDWithoutAgent{
            Type: mavenagigo.EntityTypeKnowledgeBaseVersion,
            AppID: "maven",
            ReferenceID: "versionId",
        },
    }
client.Knowledge.DeleteKnowledgeDocument(
        context.TODO(),
        "help-center",
        "getting-started",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledgeBaseReferenceID:** `string` — The reference ID of the knowledge base that contains the document to delete. All other entity ID fields are inferred from the request
    
</dd>
</dl>

<dl>
<dd>

**knowledgeDocumentReferenceID:** `string` — The reference ID of the knowledge document to delete. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.KnowledgeDeleteRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.GetKnowledgeDocument(KnowledgeBaseVersionReferenceID, KnowledgeDocumentReferenceID) -> *mavenagigo.KnowledgeDocumentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a knowledge document by its supplied version and document IDs. Response includes document content in markdown format.

The path takes the reference ID of a knowledge base version, not of the knowledge base.
`searchKnowledgeDocuments` returns it as `knowledgeBaseVersionId.referenceId` when the
document has one.

<Note>**Required permission:** `read:documents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.KnowledgeDocumentGetRequest{
        KnowledgeBaseVersionAppID: "knowledgeBaseVersionAppId",
    }
client.Knowledge.GetKnowledgeDocument(
        context.TODO(),
        "knowledgeBaseVersionReferenceId",
        "knowledgeDocumentReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledgeBaseVersionReferenceID:** `string` — The reference ID of the knowledge base version that contains the document. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**knowledgeDocumentReferenceID:** `string` — The reference ID of the knowledge document to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**knowledgeBaseVersionAppID:** `string` — The App ID of the knowledge base version.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Knowledge.PatchKnowledgeDocument(KnowledgeBaseReferenceID, KnowledgeDocumentReferenceID, request) -> *mavenagigo.KnowledgeDocumentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable knowledge document fields that can be set independently of a knowledge base version.

Unlike `getKnowledgeDocument`, the path takes the knowledge base's reference ID, not a
version's. The document is looked up in the knowledge base's live version, so a document
that is only in a version still in progress is not found.

For any changes in document content see the `createKnowledgeBaseVersion` and `createKnowledgeDocument` endpoints.

The `knowledgeBaseAppId` field can be provided to update a knowledge document in a knowledge base owned by a different app.
All other fields will overwrite the existing value on the knowledge document only if provided.

<Note>**Required permission:** `edit:documents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.KnowledgeDocumentPatchRequest{
        LlmInclusionStatus: mavenagigo.LlmInclusionStatusAlways.Ptr(),
    }
client.Knowledge.PatchKnowledgeDocument(
        context.TODO(),
        "help-center",
        "how-it-works",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledgeBaseReferenceID:** `string` — The reference ID of the knowledge base to patch.
    
</dd>
</dl>

<dl>
<dd>

**knowledgeDocumentReferenceID:** `string` — The reference ID of the knowledge document to patch.
    
</dd>
</dl>

<dl>
<dd>

**knowledgeBaseAppID:** `*string` — The App ID of the knowledge base that contains the knowledge document to patch. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**llmInclusionStatus:** `*mavenagigo.LlmInclusionStatus` 

Determines whether this document is sent to the LLM as part of a conversation.

For agents using charters, `ALWAYS` and `WHEN_RELEVANT` do the same thing: the document is searched when a matched charter references its knowledge base. `NEVER` still excludes it.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Magi
<details><summary><code>client.Magi.AskMagiStream(ConversationID, request) -> mavenagigo.StreamResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Like Ask Magi, but sends the answer as it is written, as a stream of events in the same
format as Ask a question with streaming response. Concatenate the `text` events to form the
answer; `metadata` and `action` events replace any earlier one.

The stream begins with a `start` event naming the answer's message ID and finishes with an
`end` event. If the stream could not be relayed to the end, that `end` event carries an
`error`: a `status` of 504 when Magi ran out of time, or 502 when it stopped answering. A
stream that closes without an `end` event was cut off. An error before the stream begins is
returned as an ordinary HTTP error response, as for Ask Magi.

The request is the same as for Ask Magi, except that it does not take an
`actionFormSubmission`: submit a form through Ask Magi. Call it with an access token issued
to a signed-in person, as for Ask Magi. Closing the connection stops the answer.

<Note>**Required permission:** `ask:magi`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AskMagiRequest{
        ConversationMessageID: &mavenagigo.EntityIDBase{
            ReferenceID: "x",
        },
    }
client.Magi.AskMagiStream(
        context.TODO(),
        "conversationId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversationID:** `string` — An ID you choose for this thread with Magi. Use a new ID to start a thread, or reuse one to ask a follow-up.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.AskMagiRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations
<details><summary><code>client.Organizations.Search(request) -> *mavenagigo.OrganizationsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for organizations across Maven, sorted by organization ID, ascending unless
`sortDesc` is true. An organization is returned whether or not it has agents.
A page holds at most 1000 organizations.

Only Maven staff hold this permission.

<Note>**Required permission:** `read:all-organizations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.OrganizationsSearchRequest{}
client.Organizations.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.OrganizationsSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.Create(OrganizationReferenceID, request) -> *mavenagigo.Organization</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new organization.

Only Maven staff hold this permission.

<Note>**Required permission:** `create:organization`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.CreateOrganizationRequest{
        Name: "name",
        DefaultLanguage: "defaultLanguage",
    }
client.Organizations.Create(
        context.TODO(),
        "organizationReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationReferenceID:** `string` — The reference ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.CreateOrganizationRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.Get(OrganizationReferenceID) -> *mavenagigo.Organization</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an organization by ID

<Note>**Required permission:** `read:organization`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organizations.Get(
        context.TODO(),
        "organizationReferenceId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationReferenceID:** `string` — The reference ID of the organization.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.Patch(OrganizationReferenceID, request) -> *mavenagigo.Organization</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable organization fields.
All fields will overwrite the existing value on the organization only if provided.

<Note>**Required permission:** `edit:organization`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.OrganizationPatchRequest{}
client.Organizations.Patch(
        context.TODO(),
        "organizationReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationReferenceID:** `string` — The reference ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.OrganizationPatchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.Delete(OrganizationReferenceID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an organization.

<Note>**Required permission:** `delete:organization`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organizations.Delete(
        context.TODO(),
        "organizationReferenceId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationReferenceID:** `string` — The reference ID of the organization.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.GetConversationTable(request) -> *mavenagigo.ConversationTableResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves structured conversation data across all organizations, formatted as a table, 
allowing users to group, filter, and define specific metrics to display as columns.

Only Maven staff hold this permission.

<Note>**Required permission:** `read:all-organizations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ConversationTableRequest{
        ConversationFilter: &mavenagigo.ConversationFilter{
            Languages: []string{
                "en",
                "es",
            },
        },
        TimeGrouping: mavenagigo.TimeIntervalDay.Ptr(),
        FieldGroupings: []*mavenagigo.ConversationGroupBy{
            &mavenagigo.ConversationGroupBy{
                Field: mavenagigo.ConversationFieldCategory,
            },
        },
        ColumnDefinitions: []*mavenagigo.ConversationColumnDefinition{
            &mavenagigo.ConversationColumnDefinition{
                Header: "count",
                Metric: &mavenagigo.ConversationMetric{
                    Count: &mavenagigo.ConversationCount{},
                },
            },
            &mavenagigo.ConversationColumnDefinition{
                Header: "avg_first_response_time",
                Metric: &mavenagigo.ConversationMetric{
                    Average: &mavenagigo.ConversationAverage{
                        TargetField: mavenagigo.NumericConversationFieldFirstResponseTime,
                    },
                },
            },
            &mavenagigo.ConversationColumnDefinition{
                Header: "percentile_handle_time",
                Metric: &mavenagigo.ConversationMetric{
                    Percentile: &mavenagigo.ConversationPercentile{
                        TargetField: mavenagigo.NumericConversationFieldHandleTime,
                        Percentile: 25,
                    },
                },
            },
        },
    }
client.Organizations.GetConversationTable(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ConversationTableRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.GetConversationChart(request) -> *mavenagigo.ChartResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches conversation data across all organizations, visualized in a chart format. 
Supported chart types include pie chart, date histogram, and stacked bar charts.

Only Maven staff hold this permission.

<Note>**Required permission:** `read:all-organizations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ConversationChartRequest{
        PieChart: &mavenagigo.ConversationPieChartRequest{
            ConversationFilter: &mavenagigo.ConversationFilter{
                Languages: []string{
                    "en",
                    "es",
                },
            },
            GroupBy: &mavenagigo.ConversationGroupBy{
                Field: mavenagigo.ConversationFieldCategory,
            },
            Metric: &mavenagigo.ConversationMetric{
                Count: &mavenagigo.ConversationCount{},
            },
        },
    }
client.Organizations.GetConversationChart(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ConversationChartRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Scenarios
<details><summary><code>client.Scenarios.CreateOrUpdate(request) -> *mavenagigo.Scenario</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a scenario owned by the calling app, or rename it if it already exists. A scenario
is one test of an agent, and the app that owns the suite it runs in runs it. An agent can
have at most 6,500 scenarios, not counting deleted ones; creating one more returns 400.

Only the name is set here; use patch to change the description, behavior, expected
outcome, data, suites or status. A new scenario starts `INACTIVE` with none of them set
and in no suites, and renaming an existing scenario keeps everything else.

Recreating a deleted scenario creates a new scenario under the same reference ID:
`INACTIVE`, with no description, empty data, and in no suites.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioRequest{
        ScenarioID: &mavenagigo.EntityIDBase{
            ReferenceID: "refund-over-limit",
        },
        Name: "Refund over the limit",
    }
client.Scenarios.CreateOrUpdate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ScenarioRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.Get(ScenarioReferenceID) -> *mavenagigo.Scenario</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a scenario by its reference ID. A deleted scenario returns 404.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioGetRequest{}
client.Scenarios.Get(
        context.TODO(),
        "refund-over-limit",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**scenarioReferenceID:** `string` — The reference ID of the scenario to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the scenario to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.Patch(ScenarioReferenceID, request) -> *mavenagigo.Scenario</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a scenario's mutable fields. Only the fields present in the request body change. A
missing or deleted scenario returns 404.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioPatchRequest{
        Description: mavenagigo.String(
            "A customer asks for a refund above the self-serve limit",
        ),
        Behavior: mavenagigo.String(
            "Ask for a $500 refund on order 1234, and push back once if refused.",
        ),
        ExpectedOutcome: mavenagigo.String(
            "The agent explains that refunds over $200 need a human, and offers a handoff.",
        ),
        Status: mavenagigo.ScenarioStatusActive.Ptr(),
        SuiteIDs: []*mavenagigo.EntityIDWithoutAgent{
            &mavenagigo.EntityIDWithoutAgent{
                ReferenceID: "billing",
                AppID: "my-test-app",
                Type: mavenagigo.EntityTypeScenarioSuite,
            },
        },
    }
client.Scenarios.Patch(
        context.TODO(),
        "refund-over-limit",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**scenarioReferenceID:** `string` — The reference ID of the scenario to patch.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the scenario to patch. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — The scenario's display name.
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — What the scenario tests, at most 4,096 characters. Set to null to clear it.
    
</dd>
</dl>

<dl>
<dd>

**behavior:** `*string` 

How the user behaves in the scenario's conversation, at most 65,536 characters.
Set to null to clear it. On a scenario owned by `agent-designer` whose `data` has
`questions`, it is copied from them, and setting it returns 400.

The app that runs the suite decides how it uses `behavior`. In a suite with
`appId` `magi`, a simulated user reads it and writes each user message. The
simulated user sees only `behavior` and the conversation, not `expectedOutcome`
or the actions the agent ran. It sends at most 10 messages, and it stops when
its goal is met or the agent can't help further. In a typed conversation, it fills
in and submits forms the agent shows, unless `behavior` says not to, but it can't
sign in. Write who the user is, what they want, and how they react, such as "Ask
for a $500 refund on order 1234, and push back once if refused."
    
</dd>
</dl>

<dl>
<dd>

**expectedOutcome:** `*string` 

What the conversation should achieve, which the scenario's result is judged
against, at most 65,536 characters. Set to null to clear it. On a scenario owned
by `agent-designer` whose `data` has `questions`, it is copied from them, and
setting it returns 400.

The app that runs the suite decides how it judges the result. In a suite with
`appId` `magi`, a model reads `behavior`, `expectedOutcome` and the conversation,
with each action the agent ran, its parameters, its result or error and whether
a mock answered it, the charters that matched, and the knowledge the agent
cited. It gives one pass or fail with a short reason. Wording and tone don't
count; missing, wrong or contradicting facts and actions do. It can check that
an action ran or didn't run, and what the action returned. It can't see
intelligent field values, conversation metadata, or the connected system itself,
so write what the agent must say, ask, confirm or refuse, and which actions must
or must not run. Without `expectedOutcome`, the
result passes when the agent handled the user well.
    
</dd>
</dl>

<dl>
<dd>

**data:** `map[string]any` 

The owning app's setup for the scenario, at most 64 KB as JSON. Replaces the
stored data outright; this is not a merge. `data` is defined by the owning app.
The platform stores it as given; it validates and uses it only for scenarios
owned by `agent-designer`, which api-server runs itself. On those, only the
`agent-designer` app can set `data`, and a scenario with a `behavior` or
`expectedOutcome` can't be given `questions`; either returns 400.
Every app that can read the agent can read `data`, so don't store credentials,
tokens or other secrets in it.
    
</dd>
</dl>

<dl>
<dd>

**conversationSetup:** `*mavenagigo.ScenarioConversationSetup` 

The conversation setup this scenario runs with in place of its suite's, at most
64 KB as JSON with at most 16 metadata keys. When set, it replaces the suite's
`conversationSetup` whole for this scenario; it is not merged with it. Replaces
the stored value outright. Set to null or `{}` to clear it, and the scenario runs
with its suite's again.

Because it replaces the suite's setup whole, the suite's `actionMocks` and
`defaultActionBehavior` don't apply. Without them here, each action the agent
runs calls its app, which may change real systems, such as issuing a refund.
Repeat the mocks this scenario needs.
    
</dd>
</dl>

<dl>
<dd>

**userSetup:** `[]*mavenagigo.ScenarioAppUserSetup` 

The user setup this scenario runs with in place of its suite's, at most one user
per app and at most 64 KB as JSON. When set, it replaces the suite's `userSetup`
whole for this scenario; it is not merged with it. Replaces the stored value
outright. Set to null to clear it, and the scenario runs with its suite's again.
    
</dd>
</dl>

<dl>
<dd>

**suiteIDs:** `[]*mavenagigo.EntityIDWithoutAgent` 

The suites this scenario is in, replacing its current ones. Each must already
exist on the agent and not be deleted. At most 50.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*mavenagigo.ScenarioStatus` 

The scenario's status. `DELETED` can't be set here; use the delete endpoint. An
`ACTIVE` scenario must have a `behavior`, so activating one without it, or clearing
it on an active one, returns 400. `expectedOutcome` is optional. A scenario owned by
`agent-designer` whose `data` has `questions` gets its behavior from them.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.Delete(ScenarioReferenceID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a scenario. Only an `INACTIVE` scenario can be deleted; set an `ACTIVE` scenario
to `INACTIVE` first.

The scenario is soft deleted: its status becomes `DELETED`, it is excluded from search
results, and getting it returns 404. Creating a scenario with the same reference ID
creates a new one.

Deleted scenarios cannot be modified.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioDeleteRequest{}
client.Scenarios.Delete(
        context.TODO(),
        "refund-over-limit",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**scenarioReferenceID:** `string` — The reference ID of the scenario to delete.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the scenario to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.Search(request) -> *mavenagigo.ScenarioSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the agent's scenarios. Deleted scenarios are never returned. Results are ordered
by the `sort` field (defaults to CreatedAt). Use `sortDesc` to control direction
(defaults to descending).

Pagination is limited to the first 10,000 matching scenarios: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioSearchRequest{
        Page: mavenagigo.Int(
            0,
        ),
        Size: mavenagigo.Int(
            20,
        ),
    }
client.Scenarios.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ScenarioSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.CreateOrUpdateSuite(request) -> *mavenagigo.ScenarioSuite</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a scenario suite, or rename it if it already exists. A suite is a named group of
scenarios; a scenario joins a suite through its own `suiteIds`. An agent can have at most
40 suites, not counting deleted ones; creating one more returns 400.

The app that owns a suite runs its scenarios, so create a suite under the app that should
run it, which may not be the calling app. To have Maven run a suite's scenarios, create it
with `appId` `magi`. Creating a suite under an app the agent's allowed runners don't
include returns 400.

Only the name is set here; use patch to change the description, setup, data or status. A
new suite starts `ACTIVE` with no description, no setup and empty data, and renaming an
existing suite keeps everything else. The setup is `conversationSetup`
(`ScenarioConversationSetup`: tags, metadata, response config, charter evaluation,
`actionMocks` and `defaultActionBehavior`) and `userSetup`.

Recreating a deleted suite creates a new suite under the same reference ID: `ACTIVE`,
with no description, no setup, empty data, and no scenarios.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioSuiteRequest{
        SuiteID: &mavenagigo.EntityIDBase{
            ReferenceID: "billing",
        },
        Name: "Billing",
    }
client.Scenarios.CreateOrUpdateSuite(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ScenarioSuiteRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.PatchSuite(SuiteReferenceID, request) -> *mavenagigo.ScenarioSuite</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a scenario suite's mutable fields. Only the fields present in the request body
change. A missing or deleted suite returns 404.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioSuitePatchRequest{
        Description: mavenagigo.String(
            "Refunds, invoices and plan changes",
        ),
        Status: mavenagigo.ScenarioStatusActive.Ptr(),
        ConversationSetup: &mavenagigo.ScenarioConversationSetup{
            Tags: []string{
                "billing",
            },
            Metadata: map[string]string{
                "plan": "enterprise",
            },
        },
        UserSetup: []*mavenagigo.ScenarioAppUserSetup{
            &mavenagigo.ScenarioAppUserSetup{
                AppID: "my-test-app",
                Identifiers: []*mavenagigo.AppUserIdentifier{
                    &mavenagigo.AppUserIdentifier{
                        Value: "jane@example.com",
                        Type: mavenagigo.AppUserIdentifyingPropertyTypeEmail,
                    },
                },
                Data: map[string]*mavenagigo.UserData{
                    "name": &mavenagigo.UserData{
                        Value: "Jane",
                        Visibility: mavenagigo.VisibilityTypeVisible,
                    },
                },
            },
        },
    }
client.Scenarios.PatchSuite(
        context.TODO(),
        "billing",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**suiteReferenceID:** `string` — The reference ID of the suite to patch.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the suite to patch. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — The suite's display name.
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — What the suite covers, at most 4,096 characters. Set to null to clear it.
    
</dd>
</dl>

<dl>
<dd>

**conversationSetup:** `*mavenagigo.ScenarioConversationSetup` 

How each conversation the suite's scenarios run in is set up, at most 64 KB as
JSON with at most 16 metadata keys. Replaces the stored setup outright; this is
not a merge. Set to null to clear it.

Without `actionMocks` or `defaultActionBehavior`, each action the agent runs
calls its app, which may change real systems, such as issuing a refund. To stop
that, give each action that writes an `actionMocks` entry with a
`fixedResponse`, or set `defaultActionBehavior` to a `fixedResponse`.
    
</dd>
</dl>

<dl>
<dd>

**userSetup:** `[]*mavenagigo.ScenarioAppUserSetup` 

The app users each conversation's user starts with, at most one per app and at
most 64 KB as JSON. Replaces the stored list outright; this is not a merge. Set
to null to clear it. A scenario that sets its own `userSetup` runs with that
instead.
    
</dd>
</dl>

<dl>
<dd>

**data:** `map[string]any` 

The owning app's settings for the suite, at most 64 KB as JSON. Replaces the
stored data outright; this is not a merge. `data` is defined by the owning app,
and the platform stores it as given.
Every app that can read the agent can read `data`, so don't store credentials,
tokens or other secrets in it.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*mavenagigo.ScenarioStatus` — The suite's status. `DELETED` can't be set here; use the delete endpoint.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.GetSuite(SuiteReferenceID) -> *mavenagigo.ScenarioSuite</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a scenario suite by its reference ID. A deleted suite returns 404.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioSuiteGetRequest{}
client.Scenarios.GetSuite(
        context.TODO(),
        "billing",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**suiteReferenceID:** `string` — The reference ID of the suite to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the suite to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.DeleteSuite(SuiteReferenceID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a scenario suite. Only an `INACTIVE` suite can be deleted; set an `ACTIVE` suite
to `INACTIVE` first.

The suite is soft deleted: its status becomes `DELETED`, it is excluded from search
results, and getting it returns 404. Its scenarios are kept and no longer list it in
their `suiteIds`. Creating a suite with the same reference ID creates a new one.

Deleted suites cannot be modified.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioSuiteDeleteRequest{}
client.Scenarios.DeleteSuite(
        context.TODO(),
        "billing",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**suiteReferenceID:** `string` — The reference ID of the suite to delete.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the suite to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.SearchSuites(request) -> *mavenagigo.ScenarioSuiteSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the agent's scenario suites. Deleted suites are never returned. Results are
ordered by the `sort` field (defaults to CreatedAt). Use `sortDesc` to control direction
(defaults to descending).

Pagination is limited to the first 10,000 matching scenario suites: `(page + 1) * size` must
not exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to
reach later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioSuiteSearchRequest{
        Page: mavenagigo.Int(
            0,
        ),
        Size: mavenagigo.Int(
            20,
        ),
    }
client.Scenarios.SearchSuites(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ScenarioSuiteSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.StartRun(request) -> *mavenagigo.ScenarioRun</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Start a run of scenarios. A run has at most 6,500 results, all `PENDING` at first. Its
deadline is an hour after it starts for every 100 results, at least one hour, and results
still open then become `TIMED_OUT`.

An agent can have only a few runs open at once. Starting another returns 400 until one
completes; repeating the start of a run that already exists still returns it.

A run's conversations call each action's app as usual, unless the suite's setup mocks the
action. That app may change real systems, so mock each action that writes, or set the
suite's `defaultActionBehavior` to a `fixedResponse` (see `conversationSetup` on
patchSuite).

`targets` names suites to run in: the run gets one result per scenario and suite. A target
with no `scenarioIds` runs the suite's `ACTIVE` scenarios. A scenario named in
`scenarioIds` runs whatever its status, and must be in the target's suite. A scenario never
runs twice in the same suite in one run, however it was named. The app that owns a
result's suite runs it and reports on it with patchResult.

A run of an empty suite has no results and completes at once. A scenario deleted while the
run is open gets an `ERROR` result.

<Note>**Required permission:** `create:simulations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioRunRequest{
        RunID: &mavenagigo.EntityIDBase{
            ReferenceID: "nightly-2026-10-09",
        },
        Description: mavenagigo.String(
            "Nightly billing run",
        ),
        Targets: []*mavenagigo.ScenarioRunTarget{
            &mavenagigo.ScenarioRunTarget{
                SuiteID: &mavenagigo.EntityIDWithoutAgent{
                    ReferenceID: "billing",
                    AppID: "my-test-app",
                    Type: mavenagigo.EntityTypeScenarioSuite,
                },
            },
        },
    }
client.Scenarios.StartRun(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ScenarioRunRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.GetRun(RunReferenceID) -> *mavenagigo.ScenarioRun</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a scenario run by its reference ID, with its result counts.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioRunGetRequest{}
client.Scenarios.GetRun(
        context.TODO(),
        "nightly-2026-10-09",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**runReferenceID:** `string` — The reference ID of the run to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the run to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.CancelRun(RunReferenceID) -> *mavenagigo.ScenarioRun</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel an open scenario run: it starts no more scenarios, every result still `PENDING` or
`RUNNING` gets an `ERROR` result, and the run becomes `CANCELLED`. Cancelling a run that is
already `COMPLETED` or `CANCELLED` returns it unchanged.

<Note>**Required permission:** `create:simulations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioRunCancelRequest{}
client.Scenarios.CancelRun(
        context.TODO(),
        "nightly-2026-10-09",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**runReferenceID:** `string` — The reference ID of the run to cancel. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the run to cancel. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.SearchRuns(request) -> *mavenagigo.ScenarioRunSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the agent's scenario runs. Results are ordered by the `sort` field (defaults to
CreatedAt). Use `sortDesc` to control direction (defaults to descending).

Pagination is limited to the first 10,000 matching scenario runs: `(page + 1) * size` must
not exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to
reach later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioRunSearchRequest{
        Page: mavenagigo.Int(
            0,
        ),
        Size: mavenagigo.Int(
            20,
        ),
    }
client.Scenarios.SearchRuns(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ScenarioRunSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.SearchResults(request) -> *mavenagigo.ScenarioResultSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the agent's scenario results: the results of a run, or the history of a
scenario across runs. Results are ordered by the `sort` field (defaults to CreatedAt). Use
`sortDesc` to control direction (defaults to descending).

Pagination is limited to the first 10,000 matching scenario results: `(page + 1) * size`
must not exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter
to reach later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioResultSearchRequest{
        Page: mavenagigo.Int(
            0,
        ),
        Size: mavenagigo.Int(
            20,
        ),
        Filter: &mavenagigo.ScenarioResultSearchFilter{
            RunIDs: []*mavenagigo.EntityIDWithoutAgent{
                &mavenagigo.EntityIDWithoutAgent{
                    ReferenceID: "nightly-2026-10-09",
                    AppID: "my-test-app",
                    Type: mavenagigo.EntityTypeScenarioRun,
                },
            },
        },
    }
client.Scenarios.SearchResults(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.ScenarioResultSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.GetResult(ResultID) -> *mavenagigo.ScenarioResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get one scenario result by its ID. An app that runs scenarios gets the result it was sent,
then reads its run, scenario and variant from it.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Scenarios.GetResult(
        context.TODO(),
        "sre_123",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**resultID:** `string` — The `referenceId` of the result's `scenarioResultId`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Scenarios.PatchResult(ResultID, request) -> *mavenagigo.ScenarioResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Report how a scenario is going or how it ended. An app that runs a scenario sets its
result `RUNNING` when it starts, with the `conversationIds` it runs the scenario in. When it
ends, the app sets `PASSED`, `FAILED` or `ERROR` with the `reason`. `PENDING` and
`TIMED_OUT` are set only by Maven.

Only the app that owns the result's suite can report on it, and others get a 403. Maven
runs the results in an `agent-designer` suite, and an older result may be in no suite, so
no app can report on either.

A result that already has an outcome, such as one that timed out or whose run was
cancelled, is returned unchanged, so a repeated report is harmless.

<Note>**Required permission:** `create:simulations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.ScenarioResultPatchRequest{
        Status: mavenagigo.ScenarioResultStatusPassed.Ptr(),
        ConversationIDs: []*mavenagigo.EntityIDBase{
            &mavenagigo.EntityIDBase{
                ReferenceID: "conversation-123",
            },
        },
        Reason: mavenagigo.String(
            "The agent explained the $200 limit and offered a handoff.",
        ),
    }
client.Scenarios.PatchResult(
        context.TODO(),
        "sre_123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**resultID:** `string` — The `referenceId` of the result's `scenarioResultId`.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*mavenagigo.ScenarioResultStatus` — The result's new status. `RUNNING`, `PASSED`, `FAILED` or `ERROR`.
    
</dd>
</dl>

<dl>
<dd>

**conversationIDs:** `[]*mavenagigo.EntityIDBase` 

The calling app's conversations that it runs the scenario in, on the agent under
test, at most 50. Replaces the result's `conversationIds`.
    
</dd>
</dl>

<dl>
<dd>

**reason:** `*string` 

Why the scenario passed or failed, or what went wrong for `ERROR`. Replaces the
result's `reason`.
    
</dd>
</dl>

<dl>
<dd>

**data:** `map[string]any` 

Anything else the app reports that has no field of its own, at most 64 KB as JSON.
Replaces the result's `data`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## SCIMProvisioning
<details><summary><code>client.SCIMProvisioning.Get() -> *mavenagigo.SCIMProvisioning</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the organization's SCIM provisioning. The response includes the SCIM endpoint, its connection if
one is set up, and which directory groups give which role. It also includes the email domains the
organization's SSO verified.

<Note>**Required permission:** `edit:members`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.SCIMProvisioning.Get(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.SCIMProvisioning.Create() -> *mavenagigo.SCIMProvisioningCredentials</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Set up the organization's SCIM connection. The response holds its token, which is not returned again:
give it to the identity provider now. The token lasts a year; replace it before then with
`rotateToken`.

Answers 409 when the organization already has a connection, while an earlier one is still being turned off,
or until the organization's SSO has verified a domain.

<Note>**Required permission:** `edit:members`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.SCIMProvisioning.Create(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.SCIMProvisioning.RotateToken() -> *mavenagigo.SCIMProvisioningCredentials</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Issue a new token for the organization's SCIM connection. Every earlier token stops working at once,
so the identity provider must be given the new one. The new token lasts a year.

Answers 404 when the organization has no connection, and 409 while its connection is still being turned
off.

<Note>**Required permission:** `edit:members`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.SCIMProvisioning.RotateToken(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.SCIMProvisioning.Delete() -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Turn off the organization's SCIM provisioning. Removals from the directory that have not been applied
yet are applied first. Then the identity provider's token stops working, and members it provisioned stay,
with the roles they have, and are managed through `members` from then on. A person it assigned who has not
signed in yet does not join, and role changes not yet applied are dropped. Everyone the directory
provisioned is signed out, you too if it provisioned you. The group roles are kept, and apply again if
SCIM provisioning is set up again.

Answers 409 when some removals from the directory cannot be applied yet, such as one held for the
organization's last `OWNER` or `ADMIN`; SCIM provisioning stays on. Try again shortly, or once someone
else is an `OWNER` or `ADMIN`. Answers 503 while turning off is still finishing; call again to carry it on.
Answers 404 when the organization has no connection.

<Note>**Required permission:** `edit:members`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.SCIMProvisioning.Delete(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.SCIMProvisioning.SetGroupRoles(request) -> *mavenagigo.SCIMGroupRoles</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replace which directory groups give which role. A group is named by its display name in the directory,
compared without regard to case, so the mapping follows the name, not the group: renaming a group in the
directory takes its role away, and a group renamed to a mapped name gets that role. Every provisioned
member's role follows shortly after; a member in no mapped group becomes `READER`.

`groupRoles` holds every mapping, at most 100. A group may appear once, ignoring case. `groupName` is
trimmed and must be 1 to 256 characters. Answers 400 otherwise.

<Note>**Required permission:** `edit:members`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.SCIMGroupRoles{
        GroupRoles: []*mavenagigo.SCIMGroupRole{
            &mavenagigo.SCIMGroupRole{
                GroupName: "groupName",
                Role: mavenagigo.MemberRoleOwner,
            },
            &mavenagigo.SCIMGroupRole{
                GroupName: "groupName",
                Role: mavenagigo.MemberRoleOwner,
            },
        },
    }
client.SCIMProvisioning.SetGroupRoles(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.SCIMGroupRoles` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Segments
<details><summary><code>client.Segments.Search(request) -> *mavenagigo.SegmentsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search segments.

Pagination is limited to the first 10,000 matching segments: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.SegmentsSearchRequest{}
client.Segments.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.SegmentsSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Segments.CreateOrUpdate(request) -> *mavenagigo.SegmentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a segment or create it if it doesn't exist.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.SegmentRequest{
        SegmentID: &mavenagigo.EntityIDBase{
            ReferenceID: "admin-users",
        },
        Name: "Admin users",
        Precondition: &mavenagigo.Precondition{
            Group: &mavenagigo.PreconditionGroup{
                Operator: mavenagigo.PreconditionGroupOperatorAnd,
                Preconditions: []*mavenagigo.Precondition{
                    &mavenagigo.Precondition{
                        User: &mavenagigo.MetadataPrecondition{
                            Key: "userKey",
                        },
                    },
                    &mavenagigo.Precondition{
                        User: &mavenagigo.MetadataPrecondition{
                            Key: "userKey2",
                        },
                    },
                },
            },
        },
    }
client.Segments.CreateOrUpdate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.SegmentRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Segments.Get(SegmentReferenceID) -> *mavenagigo.SegmentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a segment by its supplied ID

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.SegmentGetRequest{}
client.Segments.Get(
        context.TODO(),
        "admin-users",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**segmentReferenceID:** `string` — The reference ID of the segment to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the segment to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Segments.Patch(SegmentReferenceID, request) -> *mavenagigo.SegmentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable segment fields

The `appId` field can be provided to update a segment owned by a different app.
All other fields will overwrite the existing value on the segment only if provided.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.SegmentPatchRequest{}
client.Segments.Patch(
        context.TODO(),
        "segmentReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**segmentReferenceID:** `string` — The reference ID of the segment to update. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*mavenagigo.SegmentPatchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Segments.Delete(SegmentReferenceID) -> *mavenagigo.SegmentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft delete a segment. Only INACTIVE segments can be deleted.

Deleted segments are excluded from search results but can still be retrieved by ID for archival purposes. Creating a segment with the same referenceId as a deleted segment reclaims it: the segment keeps its identity, and every other setting comes from the request.

Deleted segments cannot be modified.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.SegmentDeleteRequest{}
client.Segments.Delete(
        context.TODO(),
        "segmentReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**segmentReferenceID:** `string` — The reference ID of the segment to delete. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the segment to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Translations
<details><summary><code>client.Translations.Translate(request) -> *mavenagigo.TranslationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Translate text from one language to another

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.TranslationRequest{
        Text: "Hello world",
        TargetLanguage: "es",
    }
client.Translations.Translate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.TranslationRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Triggers
<details><summary><code>client.Triggers.Search(request) -> *mavenagigo.EventTriggersSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `POST /v1/capabilities/search`, which searches every kind of capability
at once. It returns the fields every capability shares rather than the whole Event
Trigger; fetch one by its kind and reference ID for the rest.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.EventTriggersSearchRequest{}
client.Triggers.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.EventTriggersSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Triggers.CreateOrUpdate(request) -> *mavenagigo.EventTriggerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an event trigger or create it if it doesn't exist.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.EventTriggerRequest{
        TriggerID: &mavenagigo.EntityIDBase{
            ReferenceID: "store-in-snowflake",
        },
        Description: "Stores conversation data in Snowflake",
        Type: mavenagigo.EventTriggerTypeConversationCreated,
    }
client.Triggers.CreateOrUpdate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.EventTriggerRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Triggers.Get(TriggerReferenceID) -> *mavenagigo.EventTriggerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `GET /v1/capabilities/TRIGGER/{referenceId}`, which returns this same
object for a trigger and the equivalent for every other kind of capability.

Get an event trigger by its supplied ID

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Triggers.Get(
        context.TODO(),
        "store-in-snowflake",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**triggerReferenceID:** `string` — The reference ID of the event trigger to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Triggers.Delete(TriggerReferenceID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `DELETE /v1/capabilities/TRIGGER/{referenceId}`, which deletes any kind
of capability the same way.

Delete an event trigger

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Triggers.Delete(
        context.TODO(),
        "store-in-snowflake",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**triggerReferenceID:** `string` — The reference ID of the event trigger to delete. All other entity ID fields are inferred from the request.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Triggers.PartialUpdate(TriggerReferenceID, request) -> *mavenagigo.EventTriggerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an event trigger. `type`, `enabled`, `condition`, `schedule`, `wait` and
`rateLimit` are the editable fields. To change its name or description, use the
capabilities PATCH.

Only an `EVENT_CREATED` trigger can have a `condition`, `schedule`, `wait` or `rateLimit`.
To change `type` to anything else, set each of those that the trigger has to null in the
same request. Otherwise the request fails with a 400.

While timing is not available for the agent, setting `schedule`, `wait` or `rateLimit`
answers 400. Clearing one with an explicit null still succeeds; a trigger whose
`timingActive` is false is delivered again once none of the three is left.

`PATCH /v1/capabilities/TRIGGER/{referenceId}` with a `status` also turns a trigger on and
off, the same way it publishes and unpublishes any kind of capability.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.PartialUpdateRequest{}
client.Triggers.PartialUpdate(
        context.TODO(),
        "triggerReferenceId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**triggerReferenceID:** `string` — The reference ID of the event trigger to update. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the trigger to update. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**type_:** `*mavenagigo.EventTriggerType` 

The type of event the trigger handles. Only a trigger bound to a Function, after
this request, takes it; for any other trigger the request fails with a 400, because
the app that registered the trigger sets its type again on every install and update.
    
</dd>
</dl>

<dl>
<dd>

**enabled:** `*bool` — Whether the trigger will be called by Maven.
    
</dd>
</dl>

<dl>
<dd>

**condition:** `*mavenagigo.EventCondition` — Narrows which events fire this trigger. Omitted leaves the current condition alone; an explicit null removes it, so the trigger fires for every event again.
    
</dd>
</dl>

<dl>
<dd>

**schedule:** `*mavenagigo.TriggerSchedule` — Fires the trigger on a timer instead of on events. Omitted leaves the schedule alone; an explicit null removes it. Setting a different schedule resets its fire count; sending the same one keeps it. Changing `spec`, `endAt` or `maxFires` counts as a new schedule and restarts the count.
    
</dd>
</dl>

<dl>
<dd>

**wait:** `*mavenagigo.TriggerWait` — Fires the trigger some time after its event instead of immediately. Omitted leaves the wait alone; an explicit null removes it.
    
</dd>
</dl>

<dl>
<dd>

**rateLimit:** `*mavenagigo.TriggerRateLimit` — Caps how often the trigger is delivered. Omitted leaves the rate limit alone; an explicit null removes it.
    
</dd>
</dl>

<dl>
<dd>

**functionBinding:** `*mavenagigo.FunctionVersionBinding` 

The Function version to bind this trigger to. A null value unbinds it, so the app's
own handler runs it again.

Bind a Function only to a trigger that your own app created, for example through Agent
Designer or the Maven MCP server. An installed app registers its triggers again on every
install and update, which replaces what it set, so a trigger it owns can stop matching the
Function. To run new code in place of such a trigger, create a new trigger owned by your app
and bind that. The Function itself can belong to any app.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users
<details><summary><code>client.Users.Search(request) -> *mavenagigo.AgentUserSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search across all agent users on an agent.

Agent users are a merged view of the users created by individual apps.

Pagination is limited to the first 10,000 matching agent users: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AgentUserSearchRequest{}
client.Users.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.AgentUserSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.GetAgentUser(AgentUserID) -> *mavenagigo.AgentUser</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an agent user by its supplied ID.

Agent users are a merged view of the users created by individual apps.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Users.GetAgentUser(
        context.TODO(),
        "aus_1234567890",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agentUserID:** `string` — The ID of the agent user to get.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.DeleteAgentUser(AgentUserID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes the identifiers and user data that every app has saved for an agent user.
This is the same as calling `DELETE /users/{userId}` for each of the agent user's app users.

The agent user and its app users still exist afterwards, with no identifiers or user data.
Apps can keep writing to them; a later create or update adds data back to the same users.

Conversations, their messages and events are not modified, apart from the intelligent field values below. To wipe a conversation, use `DELETE /conversations/{conversationId}`.

If the ID belongs to an agent user that has been merged into another, the agent user it was merged into is wiped.

<Warning>This is a destructive operation and cannot be undone.</Warning>

### Intelligent fields

The agent user's intelligent field values are deleted too, and removed from their `INTELLIGENT_FIELD_VALUE_CHANGED` events; the events themselves are kept.
Unlike `DELETE /users/{userId}`, the wipe does not recompute the values. They can be computed again later from the user's remaining conversations, for example after the user sends another message; wipe those conversations first to prevent that.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Users.DeleteAgentUser(
        context.TODO(),
        "aus_1234567890",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agentUserID:** `string` — The ID of the agent user to wipe.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.CreateOrUpdate(request) -> *mavenagigo.AppUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an app user or create it if it doesn't exist.

<Warning>User data is not secret storage, even with `HIDDEN` visibility: `HIDDEN` only keeps a value away from the agent and masks it in agent user responses. Do not store credentials, tokens or other secrets in user data. To pass a per-user credential to your actions, send it as `transientData` on each ask request instead.</Warning>

When a metadata size limit is enforced for the agent, each `data` entry may be at most 8,192 bytes by default, counting the key and value together, plus one byte, in UTF-8. A larger entry returns a 400 that names the key.

<Note>**Required permission:** `ask:agent`. A user with `executionMode` `SIMULATION` also needs `create:simulations`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.AppUserRequest{
        UserID: &mavenagigo.EntityIDBase{
            ReferenceID: "user-0",
        },
        Identifiers: []*mavenagigo.AppUserIdentifier{
            &mavenagigo.AppUserIdentifier{
                Value: "joe@myapp.com",
                Type: mavenagigo.AppUserIdentifyingPropertyTypeEmail,
            },
        },
        Data: map[string]*mavenagigo.UserData{
            "name": &mavenagigo.UserData{
                Value: "Joe",
                Visibility: mavenagigo.VisibilityTypeVisible,
            },
        },
    }
client.Users.CreateOrUpdate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.AppUserRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.Get(UserID) -> *mavenagigo.AppUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an app user by its supplied ID.

Returns every user data value in full, including `HIDDEN` and `PARTIALLY_VISIBLE` ones.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.UserGetRequest{}
client.Users.Get(
        context.TODO(),
        "user-0",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userID:** `string` — The reference ID of the app user to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the app user to get. If not provided the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.Delete(UserID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes all identifiers and user data saved by the specified app for this user.
Does not modify data or identifiers saved by other apps.

The app user still exists afterwards, with no identifiers or user data, and the app can keep writing to it.
Conversations, their messages and events are not modified.
The agent user's intelligent field values are not deleted; they are recomputed without this app's data.
To wipe a conversation, use `DELETE /conversations/{conversationId}`. To wipe every app's data for a user, use `DELETE /agentusers/{agentUserId}`.

If this user is linked to a user from another app, it will not be unlinked. Unlinking of users is not yet supported.

<Warning>This is a destructive operation and cannot be undone.</Warning>

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.UserDeleteRequest{}
client.Users.Delete(
        context.TODO(),
        "user-0",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userID:** `string` — The reference ID of the app user to delete. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — The App ID of the app user to delete. If not provided the ID of the calling app will be used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Voice
<details><summary><code>client.Voice.SessionToken(request) -> *mavenagigo.VoiceSessionTokenResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a short-lived session token for authenticating voice connections.

Supports two token types:
- **webrtc**: A token for browser-based WebRTC calls. The `transport` field selects the token format:
  a token for the Maven telephony gateway (default) or a Twilio access token.
- **websocket**: An ES256 JWT for direct WebSocket connections to /v1/realtime/conversations

Session tokens are required before establishing any voice connection.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &mavenagigo.VoiceSessionTokenRequest{
        AppUserID: "x",
        Type: mavenagigo.VoiceTokenTypeWebrtc,
    }
client.Voice.SessionToken(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*mavenagigo.VoiceSessionTokenRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>
