# 美容理发店预约系统 - 数据库Schema设计

## Schema 文件结构

在 Convex 项目中，数据模型通过 `schema.ts` 文件定义，位于 `convex/` 目录下。

## 完整 Schema 设计

```typescript
// convex/schema.ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  // 用户表
  users: defineTable({
    email: v.string(),
    name: v.string(),
    phone: v.optional(v.string()),
    role: v.union(v.literal("customer"), v.literal("staff"), v.literal("admin")),
    avatar: v.optional(v.string()),
    preferences: v.optional(v.object({
      preferredServices: v.array(v.id("services")),
      preferredStaff: v.array(v.id("staff")),
      notifications: v.boolean(),
    })),
    membershipLevel: v.union(
      v.literal("basic"),
      v.literal("silver"),
      v.literal("gold"),
      v.literal("platinum")
    ),
    points: v.number(),
    isActive: v.boolean(),
    lastLoginAt: v.optional(v.number()),
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_email", ["email"])
    .index("by_role", ["role"])
    .index("by_membership", ["membershipLevel"]),

  // 服务项目表
  services: defineTable({
    name: v.string(),
    description: v.optional(v.string()),
    duration: v.number(), // 服务时长(分钟)
    price: v.number(), // 价格(分)
    category: v.string(), // 服务分类
    imageUrl: v.optional(v.string()),
    isActive: v.boolean(),
    isPopular: v.boolean(),
    order: v.number(), // 排序顺序
    requirements: v.optional(v.array(v.string())), // 服务要求
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_category", ["category"])
    .index("by_active", ["isActive"])
    .index("by_popular", ["isPopular"]),

  // 员工表
  staff: defineTable({
    userId: v.id("users"),
    displayName: v.string(),
    bio: v.optional(v.string()),
    avatar: v.optional(v.string()),
    services: v.array(v.id("services")), // 可提供的服务
    workingHours: v.object({
      monday: v.optional(v.object({
        enabled: v.boolean(),
        startTime: v.string(), // "09:00"
        endTime: v.string,    // "18:00"
        breakStart: v.optional(v.string),
        breakEnd: v.optional(v.string),
      })),
      tuesday: v.optional(v.object({
        enabled: v.boolean(),
        startTime: v.string,
        endTime: v.string,
        breakStart: v.optional(v.string),
        breakEnd: v.optional(v.string),
      })),
      wednesday: v.optional(v.object({
        enabled: v.boolean(),
        startTime: v.string,
        endTime: v.string,
        breakStart: v.optional(v.string),
        breakEnd: v.optional(v.string),
      })),
      thursday: v.optional(v.object({
        enabled: v.boolean(),
        startTime: v.string,
        endTime: v.string,
        breakStart: v.optional(v.string),
        breakEnd: v.optional(v.string),
      })),
      friday: v.optional(v.object({
        enabled: v.boolean(),
        startTime: v.string,
        endTime: v.string,
        breakStart: v.optional(v.string),
        breakEnd: v.optional(v.string),
      })),
      saturday: v.optional(v.object({
        enabled: v.boolean(),
        startTime: v.string,
        endTime: v.string,
        breakStart: v.optional(v.string),
        breakEnd: v.optional(v.string),
      })),
      sunday: v.optional(v.object({
        enabled: v.boolean(),
        startTime: v.string,
        endTime: v.string,
        breakStart: v.optional(v.string),
        breakEnd: v.optional(v.string),
      })),
    }),
    commission: v.number(), // 提成比例 (0-100)
    isActive: v.boolean(),
    rating: v.number(), // 评分 (1-5)
    totalRatings: v.number(), // 评价数量
    totalServices: v.number(), // 总服务次数
    specializations: v.array(v.string()), // 专长标签
    hireDate: v.number(), // 入职日期
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_user", ["userId"])
    .index("by_active", ["isActive"])
    .index("by_rating", ["rating"]),

  // 预约表
  appointments: defineTable({
    customerId: v.id("users"),
    staffId: v.id("staff"),
    serviceId: v.id("services"),
    startTime: v.number(), // 预约开始时间戳
    endTime: v.number(),   // 预约结束时间戳
    status: v.union(
      v.literal("pending"),    // 待确认
      v.literal("confirmed"),  // 已确认
      v.literal("in_progress"), // 进行中
      v.literal("completed"),  // 已完成
      v.literal("cancelled"),  // 已取消
      v.literal("no_show")     // 未到店
    ),
    notes: v.optional(v.string()), // 客户备注
    staffNotes: v.optional(v.string()), // 员工备注
    price: v.number(), // 实际价格(可能含折扣)
    originalPrice: v.number(), // 原价
    paid: v.boolean(), // 是否已支付
    paymentMethod: v.optional(v.union(
      v.literal("cash"),
      v.literal("card"),
      v.literal("mobile_pay"),
      v.literal("member_points")
    )),
    cancellationReason: v.optional(v.string()),
    cancelledBy: v.optional(v.union(
      v.literal("customer"),
      v.literal("staff"),
      v.literal("system")
    )),
    reminderSent: v.boolean(), // 是否已发送提醒
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_customer", ["customerId"])
    .index("by_staff", ["staffId"])
    .index("by_service", ["serviceId"])
    .index("by_start_time", ["startTime"])
    .index("by_status", ["status"])
    .index("by_date_range", ["startTime", "endTime"]),

  // 服务分类表
  serviceCategories: defineTable({
    name: v.string(),
    description: v.optional(v.string()),
    icon: v.optional(v.string()),
    color: v.string(), // 分类颜色
    order: v.number(),
    isActive: v.boolean(),
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_active", ["isActive"])
    .index("by_order", ["order"]),

  // 评价表
  reviews: defineTable({
    appointmentId: v.id("appointments"),
    customerId: v.id("users"),
    staffId: v.id("staff"),
    serviceId: v.id("services"),
    rating: v.number(), // 1-5 星评分
    comment: v.optional(v.string()),
    response: v.optional(v.string()), // 店家回复
    isVisible: v.boolean(), // 是否公开显示
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_appointment", ["appointmentId"])
    .index("by_staff", ["staffId"])
    .index("by_service", ["serviceId"])
    .index("by_visible", ["isVisible"]),

  // 店铺设置表
  shopSettings: defineTable({
    key: v.string(), // 设置键名
    value: v.any(), // 设置值
    description: v.optional(v.string()),
    updatedAt: v.number(),
  })
    .index("by_key", ["key"]),

  // 通知表
  notifications: defineTable({
    userId: v.id("users"),
    type: v.union(
      v.literal("appointment_reminder"),
      v.literal("appointment_confirmation"),
      v.literal("appointment_cancellation"),
      v.literal("promotion"),
      v.literal("system")
    ),
    title: v.string(),
    message: v.string(),
    data: v.optional(v.object({
      appointmentId: v.optional(v.id("appointments")),
      serviceId: v.optional(v.id("services")),
      staffId: v.optional(v.id("staff")),
    })),
    isRead: v.boolean(),
    createdAt: v.number(),
  })
    .index("by_user", ["userId"])
    .index("by_read", ["isRead"])
    .index("by_type", ["type"]),

  // 促销活动表
  promotions: defineTable({
    title: v.string(),
    description: v.string(),
    type: v.union(
      v.literal("discount_percentage"), // 百分比折扣
      v.literal("discount_fixed"),     // 固定金额折扣
      v.literal("free_service"),       // 免费服务
      v.literal("points_multiplier")   // 积分倍数
    ),
    value: v.number(), // 折扣值
    applicableServices: v.array(v.id("services")), // 适用服务
    minAmount: v.optional(v.number()), // 最低消费
    maxDiscount: v.optional(v.number()), // 最大折扣
    startDate: v.number(),
    endDate: v.number(),
    isActive: v.boolean(),
    usageLimit: v.optional(v.number()), // 使用次数限制
    usageCount: v.number(), // 已使用次数
    imageUrl: v.optional(v.string()),
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_active", ["isActive"])
    .index("by_date_range", ["startDate", "endDate"]),

  // 营业时间表 (特殊营业时间安排)
  businessHours: defineTable({
    date: v.number(), // 日期时间戳 (天)
    isOpen: v.boolean(),
    openTime: v.optional(v.string()), // "09:00"
    closeTime: v.optional(v.string()), // "18:00"
    note: v.optional(v.string()), // 备注 (如节假日)
    createdAt: v.number(),
  })
    .index("by_date", ["date"])
    .index("by_open", ["isOpen"]),

  // 积分记录表
  pointsHistory: defineTable({
    userId: v.id("users"),
    type: v.union(
      v.literal("earn"), // 获得
      v.literal("spend") // 消费
    ),
    amount: v.number(),
    description: v.string(),
    relatedAppointmentId: v.optional(v.id("appointments")),
    balance: v.number(), // 交易后余额
    createdAt: v.number(),
  })
    .index("by_user", ["userId"])
    .index("by_type", ["type"])
    .index("by_created", ["createdAt"]),
});
```

## 数据关系说明

### 主要关系
1. **用户 ↔ 员工**: 一对一关系 (员工也是用户)
2. **员工 ↔ 服务**: 多对多关系 (员工可提供多种服务)
3. **预约 ↔ 用户/员工/服务**: 多对一关系
4. **评价 ↔ 预约**: 一对一关系

### 索引策略
- **查询优化**: 为常用查询字段建立索引
- **复合索引**: 为多字段查询建立复合索引
- **时间索引**: 为时间范围查询建立索引

## 数据验证规则

### 用户数据验证
```typescript
const userSchema = {
  email: v.string().email(),
  name: v.string().min(1).max(50),
  phone: v.optional(v.string().regex(/^1[3-9]\d{9}$/)),
  role: v.union(v.literal("customer"), v.literal("staff"), v.literal("admin")),
};
```

### 预约数据验证
```typescript
const appointmentSchema = {
  startTime: v.number().min(Date.now()),
  endTime: v.number().min(v.number("startTime")),
  status: v.union(v.literal("pending"), v.literal("confirmed"), ...),
};
```

## 数据迁移策略

### 版本控制
```typescript
// convex/migrations/001_initial_schema.ts
export const migration001 = {
  version: 1,
  description: "初始数据库结构",
  up: async (ctx: MigrationContext) => {
    // 数据迁移逻辑
  },
  down: async (ctx: MigrationContext) => {
    // 回滚逻辑
  },
};
```

### 数据备份
- 定期备份关键数据
- 导出用户预约记录
- 保留业务统计信息

## 性能优化建议

### 查询优化
1. **分页查询**: 大数据集使用分页
2. **索引使用**: 合理使用索引提升查询速度
3. **数据预取**: 减少数据库查询次数

### 存储优化
1. **图片压缩**: 使用 WebP 格式
2. **缓存策略**: 缓存常用数据
3. **数据清理**: 定期清理过期数据

## 数据安全

### 敏感数据处理
- 电话号码加密存储
- 支付信息脱敏
- 个人信息保护

### 访问控制
- 用户只能访问自己的数据
- 员工权限分级管理
- 管理员全权限控制

## 监控指标

### 数据质量监控
- 数据完整性检查
- 重复数据检测
- 异常数据预警

### 性能监控
- 查询响应时间
- 数据库连接数
- 存储空间使用率