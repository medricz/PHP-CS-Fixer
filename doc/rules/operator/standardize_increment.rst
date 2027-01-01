==============================
Rule ``standardize_increment``
==============================

Increment and decrement operators should be used if possible.

Warning
-------

This rule is RISKY
~~~~~~~~~~~~~~~~~~

Risky when the value is not always a number: ``+= 1`` and ``-= 1`` turn
``null``, ``false`` and ``true`` into a number, while ``++`` and ``--`` keep
``false`` and ``true``, and ``--`` also keeps ``null``. For example, adding 1 to
the result of ``strpos()`` no longer gives ``1`` when nothing was found. Also
risky for elements of ``ArrayAccess`` objects, which ``++`` and ``--`` may not
be able to change.

Examples
--------

Example #1
~~~~~~~~~~

.. code-block:: diff

   --- Original
   +++ New
    <?php
   -$i += 1;
   +++$i;

Example #2
~~~~~~~~~~

.. code-block:: diff

   --- Original
   +++ New
    <?php
   -$i -= 1;
   +--$i;

Rule sets
---------

The rule is part of the following rule sets:

- `@PhpCsFixer:risky <./../../ruleSets/PhpCsFixerRisky.rst>`_
- `@Symfony:risky <./../../ruleSets/SymfonyRisky.rst>`_

References
----------

- Fixer class: `PhpCsFixer\\Fixer\\Operator\\StandardizeIncrementFixer <./../../../src/Fixer/Operator/StandardizeIncrementFixer.php>`_
- Test class: `PhpCsFixer\\Tests\\Fixer\\Operator\\StandardizeIncrementFixerTest <./../../../tests/Fixer/Operator/StandardizeIncrementFixerTest.php>`_

The test class defines officially supported behaviour. Each test case is a part of our backward compatibility promise.
