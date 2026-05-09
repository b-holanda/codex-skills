# View Guidelines

Views present data to users. In MVC, views should be focused on display, interaction markup, and light formatting. They should not own business decisions, persistence access, or complex workflows.

## Best Practices

1. **Use View Models**: Pass a view model or response DTO that contains exactly what the view needs. Avoid giving templates full domain entities or ORM objects unless the application is intentionally simple.
2. **Keep Logic Light**: Views may contain simple conditionals and loops for presentation, but business rules belong in models, services, policies, or presenters.
3. **Escape Output by Default**: Render user-provided content with automatic escaping. Use raw HTML only when the content is trusted and sanitized.
4. **Avoid Database Access in Views**: Do not query repositories, ORMs, or external APIs from templates. Load data before rendering.
5. **Use Layouts and Partials**: Reuse shared page structure, navigation, forms, and repeated components through layouts, partials, components, or includes.
6. **Keep Forms Aligned with DTOs**: Form fields should map clearly to the input model expected by the controller.
7. **Show Validation Errors Near Fields**: Preserve user-entered values and display field-specific validation messages where users can act on them.
8. **Respect Accessibility**: Use semantic HTML, labels, keyboard-friendly controls, focus states, and sufficient color contrast.
9. **Optimize Static Assets**: Bundle, minify, cache, and serve static assets appropriately for the framework and deployment target.
10. **Keep Presentation Formatting Local**: Date, currency, number, and label formatting can live in view helpers or presenters when it is purely presentational.

## View Models

Use view models to:

1. Protect templates from database schema changes.
2. Avoid exposing fields the user should not see.
3. Precompute display labels and simple derived values.
4. Represent empty states, pagination state, selected filters, and action permissions.
5. Keep forms and validation messages consistent.

## Forms

1. Include anti-CSRF protection for state-changing forms.
2. Use method and route conventions consistently.
3. Preserve submitted values when validation fails.
4. Keep server-side validation as the source of truth.
5. Disable or hide actions only as a usability hint; enforce permissions on the server.

## Error and Empty States

1. Show clear empty states for lists with no records.
2. Show validation errors without losing user input.
3. Use consistent not-found and forbidden pages.
4. Avoid exposing internal exception messages.
5. Provide retry or recovery actions when an operation can fail due to temporary conditions.

## Validation Checklist

1. Important templates render with representative view models.
2. User-generated content is escaped by default.
3. Form field names match the controller input model.
4. Empty states, error states, and permission-dependent actions are covered.
5. Critical user flows have end-to-end tests when rendering and interaction both matter.

## What to Avoid

- Do not put business workflows in templates.
- Do not run database queries from views.
- Do not render unescaped user input.
- Do not rely on client-side checks as the only validation or authorization layer.
- Do not pass large, unrelated objects into templates just because they are available.
