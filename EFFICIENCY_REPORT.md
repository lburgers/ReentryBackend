# Efficiency Report for ReentryBackend

This report identifies several areas in the codebase where efficiency could be improved.

## 1. Sequential Database Queries in `checkExists` Function (High Impact)

**Location:** `employee/employee.service.js:17-19` and `employer/employer.service.js:16-18`

**Issue:** The `checkExists` function performs two database queries sequentially when they could be run in parallel:

```javascript
const checkExists = async (dict) => {
    return (await Employee.findOne(dict)) || (await Employer.findOne(dict))
}
```

**Impact:** Every call to `checkExists` waits for the first query to complete before starting the second, doubling the latency when both queries need to run.

**Recommendation:** Use `Promise.all()` to run both queries in parallel:

```javascript
const checkExists = async (dict) => {
    const [employee, employer] = await Promise.all([
        Employee.findOne(dict),
        Employer.findOne(dict)
    ]);
    return employee || employer;
}
```

## 2. Sequential Database Queries in JWT `isRevoked` Function (High Impact)

**Location:** `lib/jwt.js:22-32`

**Issue:** The `isRevoked` function fetches employer and employee data sequentially:

```javascript
async function isRevoked(req, payload, done) {
    const employer = await employerService.getById(payload.sub);
    const employee = await employeeService.getById(payload.sub);
    // ...
}
```

**Impact:** This function runs on every authenticated request, so the sequential queries add latency to every API call.

**Recommendation:** Parallelize with `Promise.all()`.

## 3. Sequential Database Queries in `authenticate` Functions (Medium Impact)

**Location:** `employee/employee.service.js:53-57` and `employer/employer.service.js:20-24`

**Issue:** Authentication tries email first, then phone_number in separate queries:

```javascript
if (!(employee = await Employee.findOne({ email }))) {
    employee = await Employee.findOne({ phone_number });
}
```

**Recommendation:** Use MongoDB's `$or` operator to perform a single query:

```javascript
const employee = await Employee.findOne({
    $or: [{ email }, { phone_number }]
});
```

## 4. N+1 Query Problem in `getAll` Function (High Impact)

**Location:** `request/request.service.js:142-163`

**Issue:** For each request, the function fetches employer and employee data individually:

```javascript
requests = requests.map(async (request) => {
    const employer = await Employer.findById(request.employer_id)
    const employee = await Employee.findById(request.employee_id)
    // ...
})
```

**Impact:** If there are N requests, this results in 2N additional database queries.

**Recommendation:** Batch fetch all unique employer and employee IDs upfront using `$in` queries, then map them to requests.

## 5. Sequential Queries in `getById`, `generateForm`, and `sign` Functions (Medium Impact)

**Location:** `request/request.service.js:125-140`, `109-123`, `54-107`

**Issue:** These functions fetch employer and employee data sequentially after getting the request.

**Recommendation:** Use `Promise.all()` to fetch employer and employee in parallel.

## 6. Deprecated Buffer Constructor (Low Impact)

**Location:** `lib/form-filler.js:120`

**Issue:** Uses deprecated `new Buffer(0)` constructor.

**Recommendation:** Replace with `Buffer.alloc(0)`.

## 7. Code Duplication (Maintainability)

**Locations:**
- `checkExists` is duplicated in both `employee.service.js` and `employer.service.js`
- `checkToken` is duplicated in both `employee.controller.js` and `employer.controller.js`

**Recommendation:** Extract these into shared utility modules in the `lib` directory.

## Summary

The most impactful improvements would be parallelizing the database queries in items 1, 2, and 4. These changes would reduce latency on authentication, authorization, and data retrieval operations throughout the application.
