# Run and print a shell command.
def run(cmd):
  print('>> {}'.format(cmd))
  !{cmd}
  print('')

# Install apache-beam.
run('pip install --quiet apache-beam')

# Copy the input file into the local file system.
run('mkdir -p data')
run('gsutil cp gs://cloud-samples-data/bigquery/sample-transactions/transactions.csv data/')

import apache_beam as beam
import re

inputs_pattern = 'data/*'
outputs_prefix = 'outputs/part'
with beam.Pipeline() as pipeline:
  (
      pipeline
      |beam.io.ReadFromText(inputs_pattern)
      |beam.Map(lambda record: record.split(','))
      |beam.io.WriteToText(outputs_prefix)   
  )


