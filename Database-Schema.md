# User
https://github.com/rmcreyes/cpen391-backend/blob/main/models/user.js
```js
const userSchema = new Schema(
  {
    firstName: { type: String, required: true },
    lastName: { type: String, required: true },
    email: { type: String, required: true, unique: true },
    password: { type: String, required: true },
    cars: [
      {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'Car',
      },
    ],
  },
  { versionKey: false }
);
```

# Car
https://github.com/rmcreyes/cpen391-backend/blob/main/models/car.js
```js
const carSchema = new Schema(
  {
    userId: {
      type: mongoose.Schema.Types.ObjectId,
      ref: 'User',
      required: true,
    },
    carName: { type: String, required: true },
    licensePlate: { type: String, required: true, unique: true },
  },
  { versionKey: false }
);
```

# Meter
```js
const meterSchema = new Schema(
  {
    unitPrice: { type: Number, required: true },
    isOccupied: { type: Boolean, required: true, default: false },
    updated: { type: Date, default: Date.now },
    licensePlate: { type: String },
    carId: {
      type: mongoose.Schema.Types.ObjectId,
      ref: 'Car',
    },
  },
  { versionKey: false }
);
```