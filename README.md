# MUI DateRange Picker

A React date range picker implementation using @mui (v9).

<a href='https://www.npmjs.com/package/mui-v9-date-range-picker'>
    <img src='https://img.shields.io/npm/v/mui-v9-date-range-picker.svg' alt='Latest npm version'>
</a>

## Preview

![Example](/example.png?raw=true "Examplex")

## Usage

```bash
npm install mui-v9-date-range-picker --save

# or with yarn
yarn add mui-v9-date-range-picker
```

## Basic example
```tsx
import React from 'react';
import { DateRangePicker } from 'mui-v9-date-range-picker';
import type { DateRange } from 'mui-v9-date-range-picker';
import Stack from '@mui/material/Stack';
import Button from '@mui/material/Button';

type Props = {};

const App: React.FunctionComponent<Props> = (props) => {
  const [open, setOpen] = React.useState(false);
  const [_dateRange, setDateRange] = React.useState<DateRange>({});

  const toggle = () => setOpen(!open);

  return (
    <Stack sx={{ alignItems: "center" }}>
      <Button onClick={toggle} variant="contained" color="inherit" fullWidth={true}>
        Toggle the calendar
      </Button>
      <DateRangePicker open={open} toggle={toggle} onChange={(range) => setDateRange(range)} />
    </Stack>
  );
};

export default App;
```

## Types
```ts
interface DateRange {
    startDate?: Date,
    endDate?: Date
}

interface DefinedRange {
    label: string,
    startDate: Date,
    endDate: Date
}
```

## Props

| Name                  | Type                      | Required   | Default value     | Description                                                           |
|:----------------------|:--------------------------|:-----------|:------------------|:----------------------------------------------------------------------|
| `onChange`            | `(DateRange) => void`     | _required_ | -                 | handler function for providing selected date range                    |
| `toggle`              | `() => void`              | _required_ | -                 | function to show / hide the DateRangePicker                           |
| `initialDateRange`    | `DateRange`               | _optional_ | `{}`              | initially selected date range                                         |
| `minDate`             | `Date` or `string`        | _optional_ | 10 years ago      | min date allowed in range                                             |
| `maxDate`             | `Date` or `string`        | _optional_ | 10 years from now | max date allowed in range                                             |
| `definedRanges`       | `DefinedRange[]`          | _optional_ | -                 | custom defined ranges to show in the list                             |
| `closeOnClickOutside` | `boolean`                 | _optional_ | `true`            | defines if DateRangePicker will be closed when clicking outside of it |
| `wrapperClassName`    | `object`                  | _optional_ | `undefined`       | defines additional wrapper style classes                              |
| `locale`              | `Locale`  (from date-fns) | _optional_ | `undefined`       | defines locale to use (from date-fns package)                         |

## Made possible by

<a href="https://github.com/tnitn/mui-v9-date-range-picker/graphs/contributors">
  <img src="https://contributors-img.web.app/image?repo=tnitn/mui-v9-date-range-picker" alt="contributors"/>
</a>
