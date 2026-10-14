# 15 minute - timed skill test for a Go Engineer

The change is small: one function. The algorithm inside it is the whole test — which rows survive, how ties break, and what string you attach afterward. A Go engineer who reads this once can finish in 15 min.

## Task

`selectListings` in `go/main.go` returns the catalog unchanged. Make it print the residential listings a buyer sees when they ask for a modeled yield of at least 6. The array must match the reference query in Step 3.

Do the work in this order.

1. **Keep.** A listing stays when `type` is `Residential` and `yieldPercent` is at least 6. The bound is closed: 6 stays in. Compare the `yieldPercent` already stored on the listing.

2. **Order.** Sort what remains by `yieldPercent`, highest first. When two yields are equal, the lower `id` comes first. Both rules belong in the `less` function. `sort.Slice` may swap equal elements, so catalog order will not break the tie for you.

3. **Note.** Set `modeledIncomeNote` on each kept listing to `"{yieldPercent}% modeled annual yield"`, using that listing's own `yieldPercent`.

Array order matters. Field order inside each object does not.

Leave the existing API unchanged, and do not call it from your program. `main` already reads the catalog.

### Coding style

- Edit only `selectListings`. Leave `main`, `findCatalog`, and `Property` alone. The `modeledIncomeNote` field is already on the struct.
- Use the standard library. `sort` and `fmt` cover this. Do not add a dependency, and do not add a file.
- Run `gofmt` before you stop. Keep the style of `go/main.go`: tabs, short names, and the JSON tags already written.

## Steps

### 1. Create your branch from the project root before you change any code:

```bash
git checkout -b John-david-1998-03-01
```

### 2. Run the current API from the project root and leave that terminal open:

```bash
cd backend
npm install
npm run dev
```

The API listens on http://localhost:4000.

### 3. Coding and test

Implement the task above, then run your result from the project root:

```bash
cd go
go run .
```

Read the API result in another terminal, from the project root:

```bash
curl.exe "http://localhost:4000/api/properties?type=Residential&minYield=6&sort=yieldPercent&order=desc"
```

Pass if the parsed JSON is the same array, in the same order, as http://localhost:4000/api/properties?type=Residential&minYield=6&sort=yieldPercent&order=desc.
