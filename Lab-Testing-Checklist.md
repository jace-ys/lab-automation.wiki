# Lab Testing Checklist

This checklist is a quick summary of all the preparation needed to test the OD normalisation workflow in the lab using the lab automation system.

## Outline
- [ ] Select 1-2 samples for performing the OD normalisation workflow with
- [ ] Use 8 wells of a 96-well plate to illustrate the OD normalisation workflow
- [ ] Manually perform an OD normalisation to establish a benchmark
- [ ] Perform 3-5 trials of OD normalisation workflow using the lab automation system
- [ ] Validate accuracy and reproducibility of the OD normalisation workflow

## Deployment
- [ ] Publicly expose `db.redis` and `pubsub.redis` over the internet
- [ ] Run `service.control-tower`, `service.data-gateway` and `service.ot-builder` locally
- [ ] Compile and run `service.tecan-spark-relay` on the machine connected to the Tecan Spark

## Riffyn

- [ ] Formula for OD normalisation calculation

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
  - tiprack
  - plate
  - reservoir (water)
  - pipette
- [ ] Upload a generated dilution protocol through the Opentrons app for the OD normalisation workflow
- [ ] Place the plate onto the OT-2 deck for the dilution step
- [ ] Run the dilution protocol and verify the workflow works as expected
- [ ] Verify what happens if the dilution volume exceeds the well volume

## Tecan Spark

- [ ] Create a suitable OD measurement protocol for the workflow (absorbance wavelength, duration, etc.)
- [ ] Generate a template protocol to be used in the workflow
- [ ] Place the plate into the Tecan Spark for the OD measurement steps

## Misc

- [ ] Pictures and videos of automated OD normalisation workflow
- [ ] Pictures of equipment in the lab (Opentrons OT-2, Tecan Spark, ChiBio)
- [ ] Pictures of software running