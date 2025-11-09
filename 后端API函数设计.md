# 美容理发店预约系统 - 后端API函数设计

## API 函数文件结构

在 Convex 项目中，后端函数按功能模块组织，位于 `convex/` 目录下：

```
convex/
├── schema.ts                 # 数据模型定义
├── types.ts                  # TypeScript 类型定义
├── functions/
│   ├── users.ts             # 用户相关函数
│   ├── services.ts          # 服务管理函数
│   ├── staff.ts             # 员工管理函数
│   ├── appointments.ts      # 预约管理函数
│   ├── reviews.ts           # 评价管理函数
│   ├── notifications.ts     # 通知管理函数
│   ├── promotions.ts        # 促销管理函数
│   ├── shop.ts              # 店铺管理函数
│   └── analytics.ts         # 数据分析函数
└── _generated/
    ├── api.ts               # 自动生成的 API 类型
    └── server.ts            # 服务器端类型
```

## 1. 用户管理函数 (users.ts)

### 查询函数

```typescript
// convex/functions/users.ts
import { query } from "../_generated/server";
import { v } from "convex/values";

// 获取用户信息
export const getUser = query({
  args: { userId: v.id("users") },
  handler: async (ctx, args) => {
    const user = await ctx.db.get(args.userId);
    if (!user) throw new Error("用户不存在");

    // 脱敏处理
    return {
      ...user,
      phone: user.phone ? user.phone.replace(/(\d{3})\d{4}(\d{4})/, "$1****$2") : undefined,
    };
  },
});

// 根据邮箱获取用户
export const getUserByEmail = query({
  args: { email: v.string() },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("users")
      .withIndex("by_email", (q) => q.eq("email", args.email))
      .first();
  },
});

// 获取用户预约历史
export const getUserAppointments = query({
  args: {
    userId: v.id("users"),
    status: v.optional(v.union(
      v.literal("pending"),
      v.literal("confirmed"),
      v.literal("completed"),
      v.literal("cancelled")
    )),
    limit: v.optional(v.number()),
    cursor: v.optional(v.string()),
  },
  handler: async (ctx, args) => {
    let query = ctx.db
      .query("appointments")
      .withIndex("by_customer", (q) => q.eq("customerId", args.userId));

    if (args.status) {
      query = query.filter((q) => q.eq(q.field("status"), args.status));
    }

    if (args.limit) {
      return await query.take(args.limit);
    }

    return await query.collect();
  },
});

// 获取用户积分记录
export const getUserPointsHistory = query({
  args: {
    userId: v.id("users"),
    limit: v.optional(v.number()),
  },
  handler: async (ctx, args) => {
    const query = ctx.db
      .query("pointsHistory")
      .withIndex("by_user", (q) => q.eq("userId", args.userId))
      .order("desc");

    return args.limit
      ? await query.take(args.limit)
      : await query.collect();
  },
});
```

### 变更函数

```typescript
// convex/functions/users.ts (续)
import { mutation } from "../_generated/server";

// 创建用户
export const createUser = mutation({
  args: {
    email: v.string(),
    name: v.string(),
    phone: v.optional(v.string()),
    role: v.union(v.literal("customer"), v.literal("staff"), v.literal("admin")),
  },
  handler: async (ctx, args) => {
    // 检查邮箱是否已存在
    const existingUser = await ctx.db
      .query("users")
      .withIndex("by_email", (q) => q.eq("email", args.email))
      .first();

    if (existingUser) {
      throw new Error("邮箱已被注册");
    }

    const now = Date.now();
    const userId = await ctx.db.insert("users", {
      ...args,
      membershipLevel: "basic",
      points: 0,
      isActive: true,
      createdAt: now,
      updatedAt: now,
    });

    return userId;
  },
});

// 更新用户信息
export const updateUserProfile = mutation({
  args: {
    userId: v.id("users"),
    name: v.optional(v.string()),
    phone: v.optional(v.string()),
    avatar: v.optional(v.string()),
    preferences: v.optional(v.object({
      preferredServices: v.array(v.id("services")),
      preferredStaff: v.array(v.id("staff")),
      notifications: v.boolean(),
    })),
  },
  handler: async (ctx, args) => {
    const { userId, ...updates } = args;

    const user = await ctx.db.get(userId);
    if (!user) throw new Error("用户不存在");

    await ctx.db.patch(userId, {
      ...updates,
      updatedAt: Date.now(),
    });

    return true;
  },
});

// 更新用户最后登录时间
export const updateLastLogin = mutation({
  args: { userId: v.id("users") },
  handler: async (ctx, args) => {
    await ctx.db.patch(args.userId, {
      lastLoginAt: Date.now(),
    });
  },
});
```

## 2. 预约管理函数 (appointments.ts)

### 查询函数

```typescript
// convex/functions/appointments.ts
import { query } from "../_generated/server";
import { v } from "convex/values";

// 获取可用时间段
export const getAvailableTimeSlots = query({
  args: {
    staffId: v.id("staff"),
    serviceId: v.id("services"),
    date: v.number(), // 日期时间戳 (天)
  },
  handler: async (ctx, args) => {
    const staff = await ctx.db.get(args.staffId);
    const service = await ctx.db.get(args.serviceId);

    if (!staff || !service) {
      throw new Error("员工或服务不存在");
    }

    // 获取员工工作时间
    const dayOfWeek = new Date(args.date).getDay();
    const workingHours = staff.workingHours[getDayKey(dayOfWeek)];

    if (!workingHours?.enabled) {
      return [];
    }

    // 获取当天已有预约
    const startOfDay = args.date;
    const endOfDay = args.date + 24 * 60 * 60 * 1000;

    const existingAppointments = await ctx.db
      .query("appointments")
      .withIndex("by_staff", (q) => q.eq("staffId", args.staffId))
      .filter((q) =>
        q.and(
          q.gte(q.field("startTime"), startOfDay),
          q.lt(q.field("startTime"), endOfDay),
          q.neq(q.field("status"), "cancelled")
        )
      )
      .collect();

    // 生成可用时间段
    return generateAvailableSlots(
      workingHours.startTime,
      workingHours.endTime,
      service.duration,
      existingAppointments,
      args.date
    );
  },
});

// 获取预约详情
export const getAppointment = query({
  args: { appointmentId: v.id("appointments") },
  handler: async (ctx, args) => {
    const appointment = await ctx.db.get(args.appointmentId);
    if (!appointment) throw new Error("预约不存在");

    // 获取关联信息
    const [customer, staff, service] = await Promise.all([
      ctx.db.get(appointment.customerId),
      ctx.db.get(appointment.staffId),
      ctx.db.get(appointment.serviceId),
    ]);

    return {
      appointment,
      customer: {
        _id: customer._id,
        name: customer.name,
        phone: customer.phone?.replace(/(\d{3})\d{4}(\d{4})/, "$1****$2"),
      },
      staff: {
        _id: staff._id,
        displayName: staff.displayName,
        avatar: staff.avatar,
        rating: staff.rating,
      },
      service: {
        _id: service._id,
        name: service.name,
        duration: service.duration,
        price: service.price,
      },
    };
  },
});

// 获取员工预约列表
export const getStaffAppointments = query({
  args: {
    staffId: v.id("staff"),
    date: v.optional(v.number()),
    status: v.optional(v.union(
      v.literal("pending"),
      v.literal("confirmed"),
      v.literal("completed")
    )),
  },
  handler: async (ctx, args) => {
    let query = ctx.db
      .query("appointments")
      .withIndex("by_staff", (q) => q.eq("staffId", args.staffId));

    if (args.date) {
      const startOfDay = args.date;
      const endOfDay = args.date + 24 * 60 * 60 * 1000;
      query = query.filter((q) =>
        q.and(
          q.gte(q.field("startTime"), startOfDay),
          q.lt(q.field("startTime"), endOfDay)
        )
      );
    }

    if (args.status) {
      query = query.filter((q) => q.eq(q.field("status"), args.status));
    }

    return await query.order("asc").collect();
  },
});
```

### 变更函数

```typescript
// convex/functions/appointments.ts (续)
import { mutation } from "../_generated/server";

// 创建预约
export const createAppointment = mutation({
  args: {
    customerId: v.id("users"),
    staffId: v.id("staff"),
    serviceId: v.id("services"),
    startTime: v.number(),
    notes: v.optional(v.string()),
  },
  handler: async (ctx, args) => {
    const [customer, staff, service] = await Promise.all([
      ctx.db.get(args.customerId),
      ctx.db.get(args.staffId),
      ctx.db.get(args.serviceId),
    ]);

    if (!customer || !staff || !service) {
      throw new Error("用户、员工或服务不存在");
    }

    // 检查时间冲突
    const endTime = args.startTime + service.duration * 60 * 1000;
    const conflictingAppointments = await ctx.db
      .query("appointments")
      .withIndex("by_staff", (q) => q.eq("staffId", args.staffId))
      .filter((q) =>
        q.and(
          q.neq(q.field("status"), "cancelled"),
          q.or(
            q.and(
              q.lt(q.field("startTime"), args.startTime),
              q.gt(q.field("endTime"), args.startTime)
            ),
            q.and(
              q.lt(q.field("startTime"), endTime),
              q.gt(q.field("endTime"), endTime)
            ),
            q.and(
              q.gte(q.field("startTime"), args.startTime),
              q.lt(q.field("startTime"), endTime)
            )
          )
        )
      )
      .collect();

    if (conflictingAppointments.length > 0) {
      throw new Error("该时间段已被预约");
    }

    // 创建预约
    const now = Date.now();
    const appointmentId = await ctx.db.insert("appointments", {
      ...args,
      endTime,
      status: "pending",
      price: service.price,
      originalPrice: service.price,
      paid: false,
      reminderSent: false,
      createdAt: now,
      updatedAt: now,
    });

    // 发送通知
    await ctx.db.insert("notifications", {
      userId: args.customerId,
      type: "appointment_confirmation",
      title: "预约确认",
      message: `您的 ${service.name} 预约已创建，等待确认`,
      data: {
        appointmentId,
        serviceId: args.serviceId,
        staffId: args.staffId,
      },
      isRead: false,
      createdAt: now,
    });

    return appointmentId;
  },
});

// 确认预约
export const confirmAppointment = mutation({
  args: {
    appointmentId: v.id("appointments"),
    staffId: v.id("staff"), // 确认者必须是员工
  },
  handler: async (ctx, args) => {
    const appointment = await ctx.db.get(args.appointmentId);
    if (!appointment) throw new Error("预约不存在");

    if (appointment.staffId !== args.staffId) {
      throw new Error("无权确认此预约");
    }

    if (appointment.status !== "pending") {
      throw new Error("预约状态不正确");
    }

    await ctx.db.patch(args.appointmentId, {
      status: "confirmed",
      updatedAt: Date.now(),
    });

    // 发送确认通知给客户
    await ctx.db.insert("notifications", {
      userId: appointment.customerId,
      type: "appointment_confirmation",
      title: "预约已确认",
      message: "您的预约已被确认",
      data: { appointmentId: args.appointmentId },
      isRead: false,
      createdAt: Date.now(),
    });

    return true;
  },
});

// 取消预约
export const cancelAppointment = mutation({
  args: {
    appointmentId: v.id("appointments"),
    userId: v.id("users"), // 取消者
    reason: v.optional(v.string()),
  },
  handler: async (ctx, args) => {
    const appointment = await ctx.db.get(args.appointmentId);
    if (!appointment) throw new Error("预约不存在");

    // 检查权限
    const canCancel = appointment.customerId === args.userId ||
                     appointment.staffId === args.userId;

    if (!canCancel) {
      throw new Error("无权取消此预约");
    }

    if (appointment.status === "completed" || appointment.status === "cancelled") {
      throw new Error("无法取消已完成或已取消的预约");
    }

    const cancelledBy = appointment.customerId === args.userId ? "customer" : "staff";

    await ctx.db.patch(args.appointmentId, {
      status: "cancelled",
      cancellationReason: args.reason,
      cancelledBy,
      updatedAt: Date.now(),
    });

    // 发送取消通知
    const notifyUserId = appointment.customerId === args.userId
      ? appointment.staffId
      : appointment.customerId;

    await ctx.db.insert("notifications", {
      userId: notifyUserId,
      type: "appointment_cancellation",
      title: "预约已取消",
      message: `预约已被${cancelledBy === "customer" ? "客户" : "员工"}取消`,
      data: { appointmentId: args.appointmentId },
      isRead: false,
      createdAt: Date.now(),
    });

    return true;
  },
});

// 完成预约
export const completeAppointment = mutation({
  args: {
    appointmentId: v.id("appointments"),
    staffId: v.id("staff"),
    staffNotes: v.optional(v.string()),
    actualPrice: v.optional(v.number()),
  },
  handler: async (ctx, args) => {
    const appointment = await ctx.db.get(args.appointmentId);
    if (!appointment) throw new Error("预约不存在");

    if (appointment.staffId !== args.staffId) {
      throw new Error("无权完成此预约");
    }

    if (appointment.status !== "confirmed" && appointment.status !== "in_progress") {
      throw new Error("预约状态不正确");
    }

    const now = Date.now();

    // 更新预约状态
    await ctx.db.patch(args.appointmentId, {
      status: "completed",
      staffNotes: args.staffNotes,
      price: args.actualPrice || appointment.price,
      updatedAt: now,
    });

    // 更新员工服务统计
    const staff = await ctx.db.get(args.staffId);
    if (staff) {
      await ctx.db.patch(args.staffId, {
        totalServices: staff.totalServices + 1,
        updatedAt: now,
      });
    }

    // 添加积分记录
    const pointsEarned = Math.floor((args.actualPrice || appointment.price) / 100); // 每消费100元得1积分
    await ctx.db.insert("pointsHistory", {
      userId: appointment.customerId,
      type: "earn",
      amount: pointsEarned,
      description: `完成 ${appointment.serviceId} 服务`,
      relatedAppointmentId: args.appointmentId,
      balance: 0, // 需要计算当前余额
      createdAt: now,
    });

    // 更新用户积分
    const customer = await ctx.db.get(appointment.customerId);
    if (customer) {
      await ctx.db.patch(appointment.customerId, {
        points: customer.points + pointsEarned,
        updatedAt: now,
      });
    }

    return true;
  },
});
```

## 3. 服务管理函数 (services.ts)

```typescript
// convex/functions/services.ts
import { query, mutation } from "../_generated/server";
import { v } from "convex/values";

// 获取所有服务
export const getServices = query({
  args: {
    category: v.optional(v.string()),
    activeOnly: v.optional(v.boolean()),
    popularOnly: v.optional(v.boolean()),
  },
  handler: async (ctx, args) => {
    let query = ctx.db.query("services");

    if (args.activeOnly) {
      query = query.withIndex("by_active", (q) => q.eq("isActive", true));
    }

    if (args.popularOnly) {
      query = query.withIndex("by_popular", (q) => q.eq("isPopular", true));
    }

    const services = await query.collect();

    if (args.category) {
      return services.filter(service => service.category === args.category);
    }

    return services;
  },
});

// 创建服务
export const createService = mutation({
  args: {
    name: v.string(),
    description: v.optional(v.string()),
    duration: v.number(),
    price: v.number(),
    category: v.string(),
    imageUrl: v.optional(v.string()),
    isPopular: v.optional(v.boolean()),
  },
  handler: async (ctx, args) => {
    const now = Date.now();
    return await ctx.db.insert("services", {
      ...args,
      isActive: true,
      isPopular: args.isPopular || false,
      order: 0,
      createdAt: now,
      updatedAt: now,
    });
  },
});

// 更新服务
export const updateService = mutation({
  args: {
    serviceId: v.id("services"),
    name: v.optional(v.string()),
    description: v.optional(v.string()),
    duration: v.optional(v.number()),
    price: v.optional(v.number()),
    category: v.optional(v.string()),
    imageUrl: v.optional(v.string()),
    isActive: v.optional(v.boolean()),
    isPopular: v.optional(v.boolean()),
  },
  handler: async (ctx, args) => {
    const { serviceId, ...updates } = args;

    await ctx.db.patch(serviceId, {
      ...updates,
      updatedAt: Date.now(),
    });

    return true;
  },
});
```

## 4. 员工管理函数 (staff.ts)

```typescript
// convex/functions/staff.ts
import { query, mutation } from "../_generated/server";
import { v } from "convex/values";

// 获取所有员工
export const getStaff = query({
  args: {
    activeOnly: v.optional(v.boolean()),
    serviceId: v.optional(v.id("services")), // 可提供特定服务的员工
  },
  handler: async (ctx, args) => {
    let query = ctx.db.query("staff");

    if (args.activeOnly) {
      query = query.withIndex("by_active", (q) => q.eq("isActive", true));
    }

    const staff = await query.collect();

    if (args.serviceId) {
      return staff.filter(member =>
        member.services.includes(args.serviceId)
      );
    }

    return staff;
  },
});

// 获取员工详情
export const getStaffDetails = query({
  args: { staffId: v.id("staff") },
  handler: async (ctx, args) => {
    const staff = await ctx.db.get(args.staffId);
    if (!staff) throw new Error("员工不存在");

    // 获取用户信息
    const user = await ctx.db.get(staff.userId);

    // 获取服务信息
    const services = await Promise.all(
      staff.services.map(serviceId => ctx.db.get(serviceId))
    );

    // 获取评价统计
    const reviews = await ctx.db
      .query("reviews")
      .withIndex("by_staff", (q) => q.eq("staffId", args.staffId))
      .collect();

    return {
      staff,
      user: {
        _id: user._id,
        name: user.name,
        email: user.email,
        phone: user.phone,
      },
      services: services.filter(Boolean),
      reviewStats: {
        totalReviews: reviews.length,
        averageRating: reviews.length > 0
          ? reviews.reduce((sum, r) => sum + r.rating, 0) / reviews.length
          : 0,
      },
    };
  },
});

// 更新员工工作时间
export const updateStaffWorkingHours = mutation({
  args: {
    staffId: v.id("staff"),
    workingHours: v.any(), // 使用 any 类型，因为工作时间的结构比较复杂
  },
  handler: async (ctx, args) => {
    await ctx.db.patch(args.staffId, {
      workingHours: args.workingHours,
      updatedAt: Date.now(),
    });

    return true;
  },
});
```

## 5. 通知管理函数 (notifications.ts)

```typescript
// convex/functions/notifications.ts
import { query, mutation } from "../_generated/server";
import { v } from "convex/values";

// 获取用户通知
export const getUserNotifications = query({
  args: {
    userId: v.id("users"),
    unreadOnly: v.optional(v.boolean()),
    limit: v.optional(v.number()),
  },
  handler: async (ctx, args) => {
    let query = ctx.db
      .query("notifications")
      .withIndex("by_user", (q) => q.eq("userId", args.userId))
      .order("desc");

    if (args.unreadOnly) {
      query = query.filter((q) => q.eq(q.field("isRead"), false));
    }

    return args.limit
      ? await query.take(args.limit)
      : await query.collect();
  },
});

// 标记通知为已读
export const markNotificationAsRead = mutation({
  args: {
    notificationId: v.id("notifications"),
    userId: v.id("users"),
  },
  handler: async (ctx, args) => {
    const notification = await ctx.db.get(args.notificationId);
    if (!notification || notification.userId !== args.userId) {
      throw new Error("通知不存在或无权访问");
    }

    await ctx.db.patch(args.notificationId, {
      isRead: true,
    });

    return true;
  },
});

// 批量标记为已读
export const markAllNotificationsAsRead = mutation({
  args: { userId: v.id("users") },
  handler: async (ctx, args) => {
    const notifications = await ctx.db
      .query("notifications")
      .withIndex("by_user", (q) => q.eq("userId", args.userId))
      .filter((q) => q.eq(q.field("isRead"), false))
      .collect();

    await Promise.all(
      notifications.map(notification =>
        ctx.db.patch(notification._id, { isRead: true })
      )
    );

    return notifications.length;
  },
});
```

## 6. 店铺管理函数 (shop.ts)

```typescript
// convex/functions/shop.ts
import { query, mutation } from "../_generated/server";
import { v } from "convex/values";

// 获取店铺设置
export const getShopSetting = query({
  args: { key: v.string() },
  handler: async (ctx, args) => {
    const setting = await ctx.db
      .query("shopSettings")
      .withIndex("by_key", (q) => q.eq("key", args.key))
      .first();

    return setting?.value;
  },
});

// 更新店铺设置
export const updateShopSetting = mutation({
  args: {
    key: v.string(),
    value: v.any(),
    description: v.optional(v.string()),
  },
  handler: async (ctx, args) => {
    const existing = await ctx.db
      .query("shopSettings")
      .withIndex("by_key", (q) => q.eq("key", args.key))
      .first();

    const now = Date.now();

    if (existing) {
      await ctx.db.patch(existing._id, {
        value: args.value,
        description: args.description,
        updatedAt: now,
      });
    } else {
      await ctx.db.insert("shopSettings", {
        key: args.key,
        value: args.value,
        description: args.description,
        updatedAt: now,
      });
    }

    return true;
  },
});

// 获取营业时间
export const getBusinessHours = query({
  args: {
    startDate: v.number(),
    endDate: v.number(),
  },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("businessHours")
      .withIndex("by_date", (q) =>
        q.gte("date", args.startDate).lte("date", args.endDate)
      )
      .collect();
  },
});

// 设置特殊营业时间
export const setBusinessHours = mutation({
  args: {
    date: v.number(),
    isOpen: v.boolean(),
    openTime: v.optional(v.string()),
    closeTime: v.optional(v.string()),
    note: v.optional(v.string()),
  },
  handler: async (ctx, args) => {
    const existing = await ctx.db
      .query("businessHours")
      .withIndex("by_date", (q) => q.eq("date", args.date))
      .first();

    const now = Date.now();

    if (existing) {
      await ctx.db.patch(existing._id, {
        ...args,
        updatedAt: now,
      });
    } else {
      await ctx.db.insert("businessHours", {
        ...args,
        createdAt: now,
      });
    }

    return true;
  },
});
```

## 7. 数据分析函数 (analytics.ts)

```typescript
// convex/functions/analytics.ts
import { query } from "../_generated/server";
import { v } from "convex/values";

// 获取营业统计
export const getBusinessStats = query({
  args: {
    startDate: v.number(),
    endDate: v.number(),
  },
  handler: async (ctx, args) => {
    // 获取期间内的预约
    const appointments = await ctx.db
      .query("appointments")
      .withIndex("by_date_range", (q) =>
        q.gte("startTime", args.startDate).lt("startTime", args.endDate)
      )
      .collect();

    const completed = appointments.filter(a => a.status === "completed");
    const cancelled = appointments.filter(a => a.status === "cancelled");

    return {
      totalAppointments: appointments.length,
      completedAppointments: completed.length,
      cancelledAppointments: cancelled.length,
      completionRate: appointments.length > 0
        ? (completed.length / appointments.length * 100).toFixed(2) + "%"
        : "0%",
      totalRevenue: completed.reduce((sum, a) => sum + a.price, 0),
      averageRevenue: completed.length > 0
        ? Math.round(completed.reduce((sum, a) => sum + a.price, 0) / completed.length)
        : 0,
    };
  },
});

// 获取员工业绩统计
export const getStaffPerformance = query({
  args: {
    staffId: v.id("staff"),
    startDate: v.number(),
    endDate: v.number(),
  },
  handler: async (ctx, args) => {
    const appointments = await ctx.db
      .query("appointments")
      .withIndex("by_staff", (q) => q.eq("staffId", args.staffId))
      .filter((q) =>
        q.and(
          q.gte(q.field("startTime"), args.startDate),
          q.lt(q.field("startTime"), args.endDate)
        )
      )
      .collect();

    const completed = appointments.filter(a => a.status === "completed");
    const reviews = await ctx.db
      .query("reviews")
      .withIndex("by_staff", (q) => q.eq("staffId", args.staffId))
      .collect();

    return {
      totalAppointments: appointments.length,
      completedAppointments: completed.length,
      totalRevenue: completed.reduce((sum, a) => sum + a.price, 0),
      averageRating: reviews.length > 0
        ? (reviews.reduce((sum, r) => sum + r.rating, 0) / reviews.length).toFixed(1)
        : "暂无评价",
      totalReviews: reviews.length,
    };
  },
});

// 获取服务统计
export const getServiceStats = query({
  args: {
    serviceId: v.id("services"),
    startDate: v.number(),
    endDate: v.number(),
  },
  handler: async (ctx, args) => {
    const appointments = await ctx.db
      .query("appointments")
      .withIndex("by_service", (q) => q.eq("serviceId", args.serviceId))
      .filter((q) =>
        q.and(
          q.gte(q.field("startTime"), args.startDate),
          q.lt(q.field("startTime"), args.endDate)
        )
      )
      .collect();

    const completed = appointments.filter(a => a.status === "completed");

    return {
      totalBookings: appointments.length,
      completedBookings: completed.length,
      totalRevenue: completed.reduce((sum, a) => sum + a.price, 0),
      averageRating: 0, // 需要从评价表计算
    };
  },
});
```

## 工具函数

```typescript
// convex/functions/utils.ts

// 获取星期几的键名
export function getDayKey(dayOfWeek: number): string {
  const days = [
    "sunday", "monday", "tuesday", "wednesday",
    "thursday", "friday", "saturday"
  ];
  return days[dayOfWeek];
}

// 生成可用时间段
export function generateAvailableSlots(
  openTime: string,
  closeTime: string,
  duration: number,
  existingAppointments: any[],
  date: number
) {
  const slots = [];
  const [openHour, openMin] = openTime.split(":").map(Number);
  const [closeHour, closeMin] = closeTime.split(":").map(Number);

  const startTime = new Date(date);
  startTime.setHours(openHour, openMin, 0, 0);

  const endTime = new Date(date);
  endTime.setHours(closeHour, closeMin, 0, 0);

  const slotDuration = duration * 60 * 1000; // 转换为毫秒

  let currentTime = startTime.getTime();

  while (currentTime + slotDuration <= endTime.getTime()) {
    const slotEnd = currentTime + slotDuration;

    // 检查是否与现有预约冲突
    const hasConflict = existingAppointments.some(apt =>
      (currentTime < apt.endTime && slotEnd > apt.startTime)
    );

    if (!hasConflict) {
      slots.push({
        startTime: currentTime,
        endTime: slotEnd,
        available: true,
      });
    }

    currentTime = slotEnd;
  }

  return slots;
}

// 生成预约编号
export function generateBookingNumber(): string {
  const date = new Date();
  const dateStr = date.toISOString().slice(0, 10).replace(/-/g, "");
  const random = Math.floor(Math.random() * 1000).toString().padStart(3, "0");
  return `BK${dateStr}${random}`;
}
```

## API 使用示例

### 前端调用示例

```typescript
// React 组件中使用 API
import { useQuery, useMutation } from "convex/react";
import { api } from "../convex/_generated/api";

function AppointmentBooking() {
  // 查询数据
  const services = useQuery(api.services.getServices, { activeOnly: true });
  const staff = useQuery(api.staff.getStaff, { activeOnly: true });

  // 变更操作
  const createAppointment = useMutation(api.appointments.createAppointment);

  const handleBooking = async (bookingData) => {
    try {
      const appointmentId = await createAppointment(bookingData);
      console.log("预约创建成功:", appointmentId);
    } catch (error) {
      console.error("预约失败:", error.message);
    }
  };

  return (
    // JSX 组件内容
    <div>
      {/* 预约表单 */}
    </div>
  );
}
```

这套 API 设计涵盖了美容理发店预约系统的所有核心功能，提供了完整的 CRUD 操作，并包含了业务逻辑验证和错误处理。