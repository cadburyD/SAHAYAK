# SAHAYAK
### Simple AI Assistance for Healthcare Access and Knowledge

SAHAYAK is a multilingual, rule-based prescription explanation prototype designed to make verified prescription instructions easier to understand.

It aims to support healthcare accessibility by presenting prescription information in simple English, Bengali, and Hindi.

## Key Features

- Multilingual explanations in English, Bengali, and Hindi.
- Rule-based extraction of medicine and prescription details.
- Human-verification step before generating explanations.
- Safety checks for missing, unclear, or ambiguous information.
- Flags unsupported instructions for human review.
- Simple, guided interface inspired by a village pharmacy.

## How It Works

1. The user enters prescription information.
2. The user manually verifies the medicine name, strength, quantity, route, frequency, and duration.
3. SAHAYAK checks whether the entered information follows its supported input format.
4. If the information is incomplete or ambiguous, the system requests human review.
5. If the checks pass, SAHAYAK generates a simplified explanation in the selected language.

## Technology Stack

- Python
- Regular Expressions
- Gradio
- Google Colab
- Pandas

## Safety and Limitations

SAHAYAK is an experimental prototype, not a clinically validated medical system.

- It does not diagnose medical conditions or recommend medicines.
- It does not calculate or modify dosages.
- It does not infer missing prescription information.
- Ambiguous abbreviations and unsupported instructions are flagged for human review.
- Human verification is required before generating an explanation.

The generated output is intended to support understanding and must not replace instructions from a qualified healthcare professional.

## Testing

The project includes a synthetic test set of 100 items covering supported inputs and potentially ambiguous or incomplete prescription instructions.

Testing is intended to assess expected system behaviour and safety checks. It does not establish clinical accuracy or real-world medical reliability.

## Current Status

This repository contains the prototype notebook and its experimental implementation. The project is under development.

## Disclaimer

SAHAYAK is an educational and experimental project. It is not intended for independent clinical use or as a substitute for professional medical advice.
