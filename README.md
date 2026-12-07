# Filament Header Filters

Inline header filters for [Filament](https://filamentphp.com/) tables. Attach any `BaseFilter` to a column header — select dropdowns, date pickers, min/max ranges, custom multi-field schemas — as a richer alternative to `searchable(isIndividual: true)`.

## Screenshot

![Header filters in action](art/screenshot.png)

## Requirements

- PHP 8.2+
- Filament v5.12.x

The package replaces Filament's table view with a copy that adds the header filter row, so each release supports one Filament minor version. For Filament v5.11.x, use v4.x of this package. For Filament v5.10.x, use v3.x. For Filament v4.x and earlier v5.x versions, use v2.x.

## Installation

```bash
composer require leek/filament-header-filters
```

Add the `HasHeaderFilters` trait to any Livewire component that uses `InteractsWithTable` (resource list pages, custom Livewire table components):

```php
use Filament\Resources\Pages\ListRecords;
use Leek\FilamentHeaderFilters\Concerns\HasHeaderFilters;

class ListOrders extends ListRecords
{
    use HasHeaderFilters;
}
```

### Styles

Add the package stylesheet to the panel theme configured with `->viteTheme(...)`. Place it after Filament's theme import so it can adjust the table and header filter styles:

```css
@import '../../../../vendor/filament/filament/resources/css/theme.css';
@import '../../../../vendor/leek/filament-header-filters/resources/css/filament-header-filters.css';
```

Then rebuild your app assets:

```bash
npm run build
```

If you are using Vite locally, restart or keep running:

```bash
npm run dev
```

## Usage

Call `->headerFilter()` on any column and pass a filter instance.

### Dropdown filter

Use `SelectFilter` for exact-match column filtering. The default placeholder is "All".

```php
use App\Enums\OrderStatus;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Filters\SelectFilter;

TextColumn::make('status')
    ->badge()
    ->headerFilter(
        SelectFilter::make('status')
            ->options(OrderStatus::class)
            ->native(false)
    )
```

### Min/max range filter

Use a custom `Filter` with two `TextInput` fields and `->columns(2)` for a side-by-side numeric range:

```php
use Filament\Forms\Components\TextInput;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Filters\Filter;
use Illuminate\Database\Eloquent\Builder;

TextColumn::make('total_price')
    ->headerFilter(
        Filter::make('total_price_range')
            ->columns(2)
            ->schema([
                TextInput::make('min')->numeric()->placeholder('Min'),
                TextInput::make('max')->numeric()->placeholder('Max'),
            ])
            ->query(fn (Builder $query, array $data): Builder => $query
                ->when($data['min'] ?? null, fn (Builder $q, $v): Builder => $q->where('total_price', '>=', $v))
                ->when($data['max'] ?? null, fn (Builder $q, $v): Builder => $q->where('total_price', '<=', $v))
            )
    )
```

### Date range filter

Use `DatePicker` fields for a two-date range:

```php
use Filament\Forms\Components\DatePicker;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Filters\Filter;
use Illuminate\Database\Eloquent\Builder;

TextColumn::make('created_at')
    ->label('Order date')
    ->date()
    ->headerFilter(
        Filter::make('order_date_range')
            ->columns(2)
            ->schema([
                DatePicker::make('from')->placeholder('From')->native(false),
                DatePicker::make('until')->placeholder('Until')->native(false),
            ])
            ->query(fn (Builder $query, array $data): Builder => $query
                ->when($data['from'] ?? null, fn (Builder $q, $v): Builder => $q->whereDate('created_at', '>=', $v))
                ->when($data['until'] ?? null, fn (Builder $q, $v): Builder => $q->whereDate('created_at', '<=', $v))
            )
    )
```

## Behavior

- Header filters share state with panel filters (`$tableFilters`). Filter indicators, reset, and session persistence all work.
- Header filters are always live — they apply immediately on change, regardless of `deferFilters()`.
- Field labels inside header filters are auto-hidden; the column header acts as the label.
- Hidden columns' header filters are not applied to the query.

## Tips

### Hide the filters button when only using header filters

If a table has **only** header filters and no panel filters, hide the filters dropdown so the button doesn't render empty:

```php
use Filament\Tables\Enums\FiltersLayout;

public function table(Table $table): Table
{
    return $table
        ->filtersLayout(FiltersLayout::Hidden)
        ->columns([
            TextColumn::make('status')->headerFilter(/* ... */),
            // ...
        ]);
}
```

### Filacheck false positive

[Filacheck](https://github.com/LaravelDaily/FilaCheck)'s `missing-table-filters` rule doesn't recognize `->headerFilter()` and will flag tables that only use header filters. Publish the config and disable the rule:

```bash
php artisan vendor:publish --tag=filacheck-config
```

```php
// config/filacheck.php
'missing-table-filters' => [
    'enabled' => false,
],
```

## How it works

The package ships:

- `Column::macro('headerFilter', ...)`, `getHeaderFilter()`, `hasHeaderFilter()`
- `BaseFilter::macro('columnName', ...)`, `getColumnName()`, `isHeaderFilter()`
- `Table::macro('getHeaderFilters', ...)`, `hasHeaderFilters()`
- A `HasHeaderFilters` Livewire trait that wires filters into the table, seeds header filter state, and exposes `getTableHeaderFiltersForm()`
- A view override (`filament-tables::index`) that renders the header filter row under the column search row
- A small CSS file raising the z-index and lifting overflow clipping so dropdown / date picker popups escape the table container

The view override is a patched copy of Filament's table view. If you upgrade Filament and something breaks, please open an issue.

## Testing

```bash
composer test
```

## More Filament plugins by Leek

**Premium**

- [**Filament UI Plus**](https://filamentphp.com/plugins/leek-ui-plus) — Enhanced UI components: dual sub-navigation, animated sidebar, horizontal-scroll tables, loading bar, and more.
- [**Filament Workflow Engine**](https://filamentphp.com/plugins/leek-workflow-engine) — Automated workflows with a visual builder, triggers/actions, async execution, and audit logging.
- [**Filament Decision Tables**](https://filamentphp.com/plugins/leek-decision-tables) — Business rules engine with spreadsheet-style decision tables.

**Free & open source**

- [**Filament Right Click**](https://github.com/leek/filament-right-click) — Right-click context menus for table rows.
- [**Filament Subtenant Scope**](https://github.com/leek/filament-subtenant-scope) — Second-level tenancy scoping via a topnav dropdown.
- [**Filament DiceBear**](https://github.com/leek/filament-dicebear) — DiceBear avatar provider with 31 styles.

## License

MIT. See [LICENSE.md](LICENSE.md).
