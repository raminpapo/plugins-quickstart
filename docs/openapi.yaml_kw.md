# Keywords Index for openapi.yaml

## A

### addTodo
**Description**: POST operation ID for creating new TODO items; ChatGPT maps "add" intent to this operation.
**Links**: [openapi.yaml_docs.md#operation-post](openapi.yaml_docs.md#operation-post)

### addTodoRequest
**Description**: Schema component defining request body structure for POST /todos/{username} with required "todo" string property.
**Links**: [openapi.yaml_docs.md#addtodorequest-lines-77-85](openapi.yaml_docs.md#addtodorequest-lines-77-85)

### API Contract
**Description**: Machine-readable specification defining interface between ChatGPT and TODO plugin endpoints.
**Links**: [openapi.yaml_docs.md#high-level-overview](openapi.yaml_docs.md#high-level-overview)

---

## C

### ChatGPT Integration
**Description**: Natural language to API call translation enabled by this OpenAPI specification.
**Links**: [openapi.yaml_docs.md#chatgpt-integration](openapi.yaml_docs.md#chatgpt-integration), [openapi.yaml_docs.md#how-chatgpt-uses-this-spec](openapi.yaml_docs.md#how-chatgpt-uses-this-spec)

### Components
**Description**: Reusable schema definitions section containing getTodosResponse, addTodoRequest, deleteTodoRequest.
**Links**: [openapi.yaml_docs.md#section-5-components---schemas-lines-67-93](openapi.yaml_docs.md#section-5-components---schemas-lines-67-93)

### Content-Type
**Description**: application/json MIME type specified for all request/response bodies in API.
**Links**: [openapi.yaml_docs.md#content-type](openapi.yaml_docs.md#content-type), [openapi.yaml_docs.md#content-type-headers](openapi.yaml_docs.md#content-type-headers)

---

## D

### deleteTodo
**Description**: DELETE operation ID for removing TODO items by index from user's list.
**Links**: [openapi.yaml_docs.md#operation-delete](openapi.yaml_docs.md#operation-delete)

### deleteTodoRequest
**Description**: Schema component for DELETE request body requiring integer "todo_idx" parameter.
**Links**: [openapi.yaml_docs.md#deletetodorequest-lines-86-93](openapi.yaml_docs.md#deletetodorequest-lines-86-93)

### Description
**Description**: Info object field containing plugin purpose and critical username handling instructions for ChatGPT.
**Links**: [openapi.yaml_docs.md#description](openapi.yaml_docs.md#description), [openapi.yaml_docs.md#why-this-matters](openapi.yaml_docs.md#why-this-matters)

---

## E

### Error Responses
**Description**: HTTP status codes for failures; currently missing from spec (only 200 defined).
**Links**: [openapi.yaml_docs.md#missing-status-codes](openapi.yaml_docs.md#missing-status-codes), [openapi.yaml_docs.md#complete-status-codes](openapi.yaml_docs.md#complete-status-codes)

---

## G

### getTodos
**Description**: GET operation ID for retrieving user's TODO list as JSON array.
**Links**: [openapi.yaml_docs.md#section-2-paths---get-todosusername-lines-8-27](openapi.yaml_docs.md#section-2-paths---get-todosusername-lines-8-27)

### getTodosResponse
**Description**: Schema component defining response structure with "todos" array property; mismatches actual main.py implementation.
**Links**: [openapi.yaml_docs.md#gettodosresponse-lines-68-76](openapi.yaml_docs.md#gettodosresponse-lines-68-76), [openapi.yaml_docs.md#mismatch-with-mainpy](openapi.yaml_docs.md#mismatch-with-mainpy)

### Global Username
**Description**: Fallback username "global" for shared TODO list when user doesn't provide their username.
**Links**: [openapi.yaml_docs.md#critical-instruction-for-chatgpt](openapi.yaml_docs.md#critical-instruction-for-chatgpt), [openapi.yaml_docs.md#example-interaction](openapi.yaml_docs.md#example-interaction)

---

## I

### Implementation Mismatch
**Description**: Critical discrepancy where spec defines {"todos": []} but main.py returns bare array [].
**Links**: [openapi.yaml_docs.md#issues](openapi.yaml_docs.md#issues), [openapi.yaml_docs.md#discrepancies-with-implementation](openapi.yaml_docs.md#discrepancies-with-implementation)

### Info Object
**Description**: Metadata section containing title "TODO Plugin", description with ChatGPT instructions, and version "v1".
**Links**: [openapi.yaml_docs.md#info-object](openapi.yaml_docs.md#info-object)

### Intent Matching
**Description**: ChatGPT process of mapping user natural language to specific API operations using summaries and operationIds.
**Links**: [openapi.yaml_docs.md#example-user-input--operation-mapping](openapi.yaml_docs.md#example-user-input--operation-mapping), [openapi.yaml_docs.md#chatgpt-processing](openapi.yaml_docs.md#chatgpt-processing)

---

## J

### JSON Pointer
**Description**: $ref syntax for referencing schema components like '#/components/schemas/getTodosResponse'.
**Links**: [openapi.yaml_docs.md#schema-reference](openapi.yaml_docs.md#schema-reference)

---

## O

### OpenAPI 3.0.1
**Description**: Specification version used for API documentation; stable and widely supported format.
**Links**: [openapi.yaml_docs.md#openapi-version](openapi.yaml_docs.md#openapi-version)

### operationId
**Description**: Unique identifier for each API operation (getTodos, addTodo, deleteTodo) used by ChatGPT and code generators.
**Links**: [openapi.yaml_docs.md#operationid](openapi.yaml_docs.md#operationid), [openapi.yaml_docs.md#operationid-1](openapi.yaml_docs.md#operationid-1)

---

## P

### Parameters
**Description**: API input specifications including path parameter {username} required for all TODO endpoints.
**Links**: [openapi.yaml_docs.md#parameters](openapi.yaml_docs.md#parameters), [openapi.yaml_docs.md#parameter-location](openapi.yaml_docs.md#parameter-location)

### Path Template
**Description**: URL pattern /todos/{username} with curly braces indicating dynamic path parameter.
**Links**: [openapi.yaml_docs.md#path-definition](openapi.yaml_docs.md#path-definition)

---

## R

### Request Body
**Description**: JSON payload required for POST (addTodoRequest) and DELETE (deleteTodoRequest) operations.
**Links**: [openapi.yaml_docs.md#request-body](openapi.yaml_docs.md#request-body), [openapi.yaml_docs.md#request-body-1](openapi.yaml_docs.md#request-body-1)

### required
**Description**: OpenAPI constraint marking mandatory fields; incorrectly duplicated at property level in schemas.
**Links**: [openapi.yaml_docs.md#required-fields](openapi.yaml_docs.md#required-fields), [openapi.yaml_docs.md#duplicate](openapi.yaml_docs.md#duplicate)

### RESTful Design
**Description**: Resource-oriented API architecture using HTTP verbs on /todos/{username} path.
**Links**: [openapi.yaml_docs.md#path-definition](openapi.yaml_docs.md#path-definition), [openapi.yaml_docs.md#design-issue](openapi.yaml_docs.md#design-issue)

### Responses
**Description**: HTTP status codes and response body schemas; currently only 200 OK defined, missing error codes.
**Links**: [openapi.yaml_docs.md#responses](openapi.yaml_docs.md#responses), [openapi.yaml_docs.md#responses-1](openapi.yaml_docs.md#responses-1)

---

## S

### Schema
**Description**: JSON Schema definitions in components section describing data structures for requests and responses.
**Links**: [openapi.yaml_docs.md#section-5-components---schemas-lines-67-93](openapi.yaml_docs.md#section-5-components---schemas-lines-67-93)

### Security Scheme
**Description**: Authentication configuration completely missing from spec; no auth defined.
**Links**: [openapi.yaml_docs.md#no-security-scheme-defined](openapi.yaml_docs.md#no-security-scheme-defined), [openapi.yaml_docs.md#should-have](openapi.yaml_docs.md#should-have)

### Servers
**Description**: Base URL configuration hard-coded to http://localhost:5003; not dynamic.
**Links**: [openapi.yaml_docs.md#servers](openapi.yaml_docs.md#servers), [openapi.yaml_docs.md#dynamic-host-issue](openapi.yaml_docs.md#dynamic-host-issue)

### Specification
**Description**: OpenAPI document defining complete API contract in YAML format for ChatGPT consumption.
**Links**: [openapi.yaml_docs.md#high-level-overview](openapi.yaml_docs.md#high-level-overview)

### Status Code
**Description**: HTTP response codes; only 200 OK defined, should include 201, 400, 404, 500.
**Links**: [openapi.yaml_docs.md#status-code](openapi.yaml_docs.md#status-code), [openapi.yaml_docs.md#incomplete-status-codes](openapi.yaml_docs.md#incomplete-status-codes)

### Summary
**Description**: Brief operation description used by ChatGPT for intent matching (e.g., "Get the list of todos").
**Links**: [openapi.yaml_docs.md#summary](openapi.yaml_docs.md#summary), [openapi.yaml_docs.md#summary-1](openapi.yaml_docs.md#summary-1)

---

## T

### todo_idx
**Description**: Integer property in deleteTodoRequest specifying zero-based index of TODO to delete.
**Links**: [openapi.yaml_docs.md#property-todo_idx](openapi.yaml_docs.md#property-todo_idx), [openapi.yaml_docs.md#missing-constraints-2](openapi.yaml_docs.md#missing-constraints-2)

---

## U

### Username Parameter
**Description**: Required path parameter identifying which user's TODO list to access; lacks validation constraints.
**Links**: [openapi.yaml_docs.md#parameters](openapi.yaml_docs.md#parameters), [openapi.yaml_docs.md#security-issue](openapi.yaml_docs.md#security-issue)

---

## V

### Validation
**Description**: Input constraint checking; missing from schemas (no minLength, maxLength, pattern rules).
**Links**: [openapi.yaml_docs.md#missing-constraints](openapi.yaml_docs.md#missing-constraints), [openapi.yaml_docs.md#add-validation-constraints](openapi.yaml_docs.md#add-validation-constraints)

### Version
**Description**: API version string "v1" in info object; should use semantic versioning.
**Links**: [openapi.yaml_docs.md#version](openapi.yaml_docs.md#version)

---

## Y

### YAML
**Description**: Human-readable data serialization format used for OpenAPI specification document.
**Links**: [openapi.yaml_docs.md#file-metadata](openapi.yaml_docs.md#file-metadata)

---

## Total Keywords

**Count**: 32 keywords across 15 alphabetical categories

**Categories**: A(3), C(3), D(3), E(1), G(3), I(3), J(1), O(2), P(3), R(4), S(6), T(1), U(1), V(2), Y(1)

---

**Index Generation Details:**
- Source File: openapi.yaml
- Generated: 2025-11-18
- Repository: plugins-quickstart
- Commit: 0763ac2bc52f45f3c09f71f6c1a7890b75277dc5
