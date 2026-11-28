# element-plus-vite-starter

> A starter kit for Element Plus with Vite

- Preview: <https://vite-starter.element-plus.org>

This is an example of on-demand element-plus with [unplugin-vue-components](https://github.com/antfu/unplugin-vue-components).

> If you want to import all, it may be so simple that no examples are needed. Just follow [quickstart | Docs](https://element-plus.org/zh-CN/guide/quickstart.html) and import them.

If you just want an on-demand import example `manually`, you can check [unplugin-element-plus/examples/vite](https://github.com/element-plus/unplugin-element-plus/tree/main/examples/vite).

If you want to a nuxt starter, see [element-plus-nuxt-starter](https://github.com/element-plus/element-plus-nuxt-starter/).

## Project setup

```bash
# we recommend using pnpm to install dependencies
pnpm install

# if you are using npm or yarn, please install dependencies manually
# npm install
# yarn install
```

### Compiles and hot-reloads for development

```bash
pnpm dev
```

### Compiles and minifies for production

```bash
pnpm build
```

## Usage

```bash
git clone https://github.com/element-plus/element-plus-vite-starter
cd element-plus-vite-starter
pnpm i
pnpm dev
```

### Custom theme

Run `pnpm dev` and select **Table Theming** in the sidebar to compare two tables. Use the header's dark mode toggle to see how their colors follow the active palette. [Demo source](src/pages/theming.vue)

#### Shared defaults with Sass

Set the defaults for every table in the `$table` map in the existing `@forward ... with` block. The example sets `header-bg-color` to `var(--ep-fill-color-light)` and `header-text-color` to `var(--ep-text-color-primary)`. [Theme configuration](src/styles/element/index.scss)

Vite injects that configuration through `scss.additionalData` before compiling the on-demand component styles. Sass supplies the defaults that Element Plus emits as CSS custom properties on `.ep-table`. At runtime, the CSS cascade determines the values each table uses. [Vite configuration](vite.config.ts)

Look for `$table` in `node_modules/element-plus/theme-chalk/src/common/var.scss` to see the available keys for the installed version.

#### One table with CSS custom properties

Add `class="accent-table"` to the `<el-table>` you want to style and set `--ep-table-header-bg-color` on that element. Element Plus declares this property on each table, so setting it on `:root` or a wrapper leaves the table's own value in effect.

In a Vue component, write the `.accent-table` rule inside `<style scoped>`, as the demo does. Vue adds a scope attribute selector, which gives the rule higher specificity than `.ep-table`. In a global stylesheet, use `.ep-table.accent-table` for the same effect. A plain global `.accent-table` rule has the same specificity as `.ep-table`, so the stylesheet order decides which value applies.

Use `:root` to change a shared CSS token. For a full palette change, configure `$colors` in Sass so Element Plus also generates the derived shades.

This starter uses the `ep` namespace. If your project uses the default `el` namespace, replace every `--ep-*` name with `--el-*` in the Sass configuration and the CSS override, including references inside `var(...)`. For a global stylesheet, use `.el-table.accent-table`. [Element Plus theming guide](https://element-plus.org/en-US/guide/theming.html)
