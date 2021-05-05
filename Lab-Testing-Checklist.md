# Lab Testing Checklist

This checklist is a quick summary of all the preparation needed to test the OD normalisation workflow in the lab using the lab automation system.

## Misc
- [ ] Select the samples for performing the OD normalisation workflow with
- [ ] Validate accuracy and reproducibility of the OD normalisation workflow

## Opentrons OT-2

- [ ] Check the inventory of deck instruments and update `service.ot-builder` to reflect them
  - `corning_96_wellplate_360ul_flat`
  - `opentrons_96_tiprack_300ul`
  - `usascientific_12_reservoir_22ml`
  - `nest_12_reservoir_15ml`
  - `opentrons_6_tuberack_falcon_50ml_conical`
  - `p300_single`
  - `p300_multi`
  - `p300_multi_gen2`
- [ ] Set up the deck instruments for the OD normalisation workflow
- [ ] Upload a generated dilution protocol to the Opentrons app for the OD normalisation workflow
- [ ] Test the generated dilution protocol for the OD normalisation workflow

## Tecan Spark

## ChiBio