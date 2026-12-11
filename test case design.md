# Test Case Design Techniques

## Introduction

Test Case Design Techniques help software testers identify defects systematically while reducing unnecessary test cases.

## 1. Equivalence Partitioning

Divides input data into valid and invalid groups.

Example:
Age requirement: 18 to 60.

- Invalid partition: Below 18
- Valid partition: 18 to 60
- Invalid partition: Above 60

## 2. Boundary Value Analysis

Tests values at the boundaries of an input range.

Example:
Age requirement: 18 to 60.

Test values:
17, 18, 19, 59, 60, 61.

## 3. Decision Table Testing

Tests different combinations of conditions and their expected outcomes.

Example:

| Username | Password | Expected Result |
|---|---|---|
| Valid | Valid | Login successful |
| Valid | Invalid | Login rejected |
| Invalid | Valid | Login rejected |
| Invalid | Invalid | Login rejected |

## 4. State Transition Testing

Validates application behavior when it moves between different states.

Example:
An account gets locked after three consecutive unsuccessful login attempts.

## 5. Error Guessing

Uses tester experience and knowledge to identify potential defects.

Examples:
- Empty input fields
- Special characters
- Excessively long inputs
- Multiple button clicks
- Unexpected spaces

## Conclusion

These five test design techniques provide a foundation for designing effective test cases and improving software quality.
