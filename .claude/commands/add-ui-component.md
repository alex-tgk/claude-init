# Add UI Component

Generate a new React component with TypeScript, tests, Storybook, and full documentation following component library best practices.

## Task

Create a production-ready React component with complete testing and documentation:

1. **Component Layer Selection**
   - Atom: Basic building block (Button, Input, Badge)
   - Molecule: Combination of atoms (Alert, Card, Dropdown)
   - Organism: Complex feature (DataTable, Dialog, CommandPalette)

2. **File Structure**
   ```
   src/components/{layer}/{ComponentName}/
   ├── {ComponentName}.tsx
   ├── {ComponentName}.test.tsx
   ├── {ComponentName}.stories.tsx
   └── index.ts
   ```

3. **Component Implementation ({ComponentName}.tsx)**

   **Required Elements:**
   - TypeScript interface extending HTML element
   - forwardRef for ref forwarding
   - Variant/size discriminated unions
   - Boolean props with is* prefix
   - JSDoc with @example tags
   - displayName set
   - cn() utility for className merging
   - Accessibility (ARIA, keyboard)

   **Template:**
   ```typescript
   import { forwardRef, type HTMLAttributes } from 'react';
   import { cn } from '../../../utils/cn';

   export type {ComponentName}Variant = 'primary' | 'secondary';
   export type {ComponentName}Size = 'sm' | 'md' | 'lg';

   /**
    * {ComponentName} component
    *
    * @example
    * ```tsx
    * <{ComponentName} variant="primary" size="md">
    *   Content
    * </{ComponentName}>
    * ```
    */
   export interface {ComponentName}Props extends HTMLAttributes<HTMLElement> {
     variant?: {ComponentName}Variant;
     size?: {ComponentName}Size;
     isDisabled?: boolean;
   }

   export const {ComponentName} = forwardRef<HTMLElement, {ComponentName}Props>(
     ({ variant = 'primary', size = 'md', isDisabled, className, ...props }, ref) => {
       return (
         <div
           ref={ref}
           className={cn(
             // Base styles
             'transition-all duration-110',
             // Variants
             { 'bg-brand-60': variant === 'primary' },
             // Sizes
             { 'h-10': size === 'md' },
             // States
             { 'opacity-60': isDisabled },
             className
           )}
           {...props}
         />
       );
     }
   );

   {ComponentName}.displayName = '{ComponentName}';
   ```

4. **Tests ({ComponentName}.test.tsx)**

   **Required Test Cases:**
   - Renders correctly
   - Applies variant styles
   - Applies size styles
   - Handles disabled state
   - Forwards ref correctly
   - Accessibility (ARIA labels)
   - Keyboard navigation
   - User interactions (clicks, focus)
   - Edge cases

   **Template:**
   ```typescript
   import { render, screen } from '@testing-library/react';
   import userEvent from '@testing-library/user-event';
   import { describe, it, expect, vi } from 'vitest';
   import { {ComponentName} } from './{ComponentName}';

   describe('{ComponentName}', () => {
     it('renders correctly', () => {
       render(<{ComponentName}>Content</{ComponentName}>);
       expect(screen.getByText('Content')).toBeInTheDocument();
     });

     it('applies variant styles', () => {
       render(<{ComponentName} variant="primary">Content</{ComponentName}>);
       expect(screen.getByText('Content')).toHaveClass('bg-brand-60');
     });

     it('forwards ref', () => {
       const ref = vi.fn();
       render(<{ComponentName} ref={ref}>Content</{ComponentName}>);
       expect(ref).toHaveBeenCalled();
     });

     // Add more tests...
   });
   ```

5. **Storybook Stories ({ComponentName}.stories.tsx)**

   **Required Stories:**
   - Default
   - All variants
   - All sizes
   - Disabled state
   - Interactive example
   - Accessibility example

   **Template:**
   ```typescript
   import type { Meta, StoryObj } from '@storybook/react';
   import { {ComponentName} } from './{ComponentName}';

   const meta: Meta<typeof {ComponentName}> = {
     title: '{Layer}/{ComponentName}',
     component: {ComponentName},
     tags: ['autodocs'],
     argTypes: {
       variant: {
         control: 'select',
         options: ['primary', 'secondary'],
       },
     },
   };

   export default meta;
   type Story = StoryObj<typeof {ComponentName}>;

   export const Default: Story = {
     args: {
       variant: 'primary',
       children: 'Default Component',
     },
   };

   export const AllVariants: Story = {
     render: () => (
       <div className="flex gap-4">
         <{ComponentName} variant="primary">Primary</{ComponentName}>
         <{ComponentName} variant="secondary">Secondary</{ComponentName}>
       </div>
     ),
   };
   ```

6. **Index Export (index.ts)**
   ```typescript
   export { {ComponentName} } from './{ComponentName}';
   export type {
     {ComponentName}Props,
     {ComponentName}Variant,
     {ComponentName}Size,
   } from './{ComponentName}';
   ```

7. **Update Library Exports**
   - Add to `src/components/{layer}/index.ts`
   - Add to `src/index.ts` (main export)

## Expected Deliverables

- [ ] Component implemented with TypeScript
- [ ] All props have JSDoc documentation
- [ ] forwardRef implemented correctly
- [ ] Tests written (95%+ coverage)
- [ ] All test cases passing
- [ ] Storybook stories created
- [ ] Multiple story variants
- [ ] Accessibility tested
- [ ] Exported from library index
- [ ] Tailwind classes using design tokens

## Quality Checklist

- [ ] TypeScript strict mode passes
- [ ] No ESLint warnings
- [ ] Prettier formatted
- [ ] Tests pass: `npm test {ComponentName}`
- [ ] Coverage ≥95%: `npm run test:coverage`
- [ ] Storybook renders: `npm run storybook`
- [ ] Accessibility audit passes in Storybook
- [ ] Component works in dark mode
- [ ] Keyboard navigation works
- [ ] Focus states visible

## After Creation

1. Run tests: `npm test {ComponentName}.test`
2. View in Storybook: `npm run storybook`
3. Check coverage: `npm run test:coverage`
4. Test accessibility: Check Storybook a11y addon
5. Build library: `npm run build`
6. Use in app: `import { {ComponentName} } from '@library/ui'`

Use the ui-component-library-developer agent for implementation guidance.
