# API Reference

MineStaff provides an API for other plugins.

## Accessing the API
```java
import me.ycxmbo.mineStaff.api.MineStaffAPI;

MineStaffAPI.get().ifPresent(api -> {
    if (api.isStaffMode(player)) {
        // Custom integration
    }
});
