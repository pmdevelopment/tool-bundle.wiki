## PhpExtension

Provides "instanceof" as condition:

    {% if var is instanceof('AppBundle\\Entity\Foo') %}
        It's a foo!
    {% endif %}