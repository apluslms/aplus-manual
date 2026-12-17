Early submission bonus example
==============================

This mock module demonstrates the early submission bonus configuration.
Its early cutoff matches the normal deadline used by the other A+ Manual
modules. The module itself closes one day later so the early cutoff is within
the module's opening and closing times.

The early bonus settings apply to every assignment in this module. The
`early-time` option sets the bonus cutoff, which must fall after the module
opens and before it closes. A submission must be made before that timestamp to
qualify; one submitted exactly at the cutoff does not.

`early-bonus` sets the extra-points fraction: for example, 0.1 adds 10% to
points earned. The valueless `early-bonus-in-use` flag activates the configured
bonus; without it, no bonus is applied.

Optionally, `early-bonus-decay-steps` sets the number of equal reductions between
the early cutoff and module deadline. The default is 1, which removes the full
bonus at the early cutoff. Larger values reduce the bonus in equal amounts at
each step boundary; setting it to 0 makes the bonus decay linearly.

.. toctree::

  exercise

.. aplusmeta::
  :close-time: 2030-12-31 12:00
  :early-time: 2030-12-30 12:00
  :early-bonus: 0.1
  :early-bonus-in-use:
  :early-bonus-decay-steps: 0
