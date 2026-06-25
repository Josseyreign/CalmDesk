## 4.8 CODE IMPLEMENTATION

The codebase is organized into a modular architecture, utilizing Next.js App Router for frontend routing and server-side logic, coupled with Convex for backend data management. Below are key architectural sections demonstrating the core implementation logic.

### 4.8.1 Frontend Dashboard Architecture & Kanban Logic
The main dashboard utilizes React Server and Client Components to render a highly interactive interface. By leveraging the `useQuery` hook from Convex, the application fetches data reactively. The core of the productivity suite is driven by the `KanbanBoard` component, which utilizes `@hello-pangea/dnd` for complex drag-and-drop state management.

```tsx
// Excerpt from: app/loggedin/page.tsx
"use client";
import { useQuery } from "convex/react";
import { api } from "@/convex/_generated/api";
import { KanbanBoard } from "@/components/kanban-board";

export default function DashboardPage() {
  const tasks = useQuery(api.tasks.getTasks);

  return (
    <div className="max-w-[1600px] mx-auto flex flex-col lg:flex-row gap-8 px-0">
      <div className="w-full lg:w-[80%] min-w-0">
        {tasks === undefined ? (
          <div className="flex flex-col lg:flex-row gap-6 h-full items-stretch animate-pulse">
            <div className="flex-1 bg-card/40 rounded-[2.5rem] p-5 h-[800px]" />
          </div>
        ) : (
          <div className="px-4 md:px-0">
            <KanbanBoard initialTasks={tasks} />
          </div>
        )}
      </div>
    </div>
  );
}
```

### 4.8.2 Global Layout & Provider Wrappers
The application root enforces consistent styling, font-loading, and global context providers (like Themes and Toast notifications) across all routes without re-rendering upon navigation.

```tsx
// Excerpt from: app/layout.tsx
import { Inter } from "next/font/google";
import { ThemeProvider } from "@/components/theme-provider";
import { Toaster } from "sonner";

const inter = Inter({ subsets: ["latin"] });

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body className={inter.className}>
        <ThemeProvider attribute="class" defaultTheme="system" enableSystem>
          {children}
          <Toaster position="bottom-right" richColors closeButton />
        </ThemeProvider>
      </body>
    </html>
  );
}
```

### 4.8.3 NextAuth Configuration & Security Integration
To ensure secure authentication, NextAuth is configured alongside a custom `ConvexAdapter`. Sessions generate a JWT signed with RS256, enabling the Convex backend to cryptographically verify user identities seamlessly.

```typescript
// Excerpt from: auth.ts
import { ConvexAdapter } from "@/app/ConvexAdapter";
import { SignJWT, importPKCS8 } from "jose";
import NextAuth from "next-auth";
import Google from "next-auth/providers/google";

export const { handlers, signIn, signOut, auth } = NextAuth({
  providers: [Google],
  adapter: ConvexAdapter,
  callbacks: {
    async session({ session }) {
      const privateKey = await importPKCS8(process.env.CONVEX_AUTH_PRIVATE_KEY!, "RS256");
      const convexToken = await new SignJWT({ sub: session.userId })
        .setProtectedHeader({ alg: "RS256" })
        .setIssuedAt()
        .setExpirationTime("1h")
        .sign(privateKey);
      return { ...session, convexToken };
    },
  },
});
```

### 4.8.4 Database Schema Definition
The database schema dictates the structure of application data, employing strict TypeScript validation to enforce data integrity across complex relations (e.g., Tasks, Moods, Journals).

```typescript
// Excerpt from: convex/schema.ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  tasks: defineTable({
    userId: v.id("users"),
    title: v.string(),
    description: v.optional(v.string()),
    status: v.union(v.literal("todo"), v.literal("in-progress"), v.literal("completed")),
  }).index("by_user", ["userId"]),
  journals: defineTable({
    userId: v.id("users"),
    content: v.string(),
    mood: v.optional(v.string()),
    date: v.number(),
  }).index("by_user", ["userId"]),
});
```

### 4.8.5 Backend API Modules
Mutations are isolated server functions ensuring that data writing is transactional. They implement strict authorization checks by retrieving the `ViewerId` before modifying tables.

```typescript
// Excerpt from: convex/journals.ts
import { v } from "convex/values";
import { mutation, query } from "./_generated/server";
import { getViewerId } from "./auth";

export const createJournal = mutation({
  args: {
    title: v.optional(v.string()),
    content: v.string(),
    mood: v.optional(v.string()),
    date: v.number(),
  },
  handler: async (ctx, args) => {
    const userId = await getViewerId(ctx);
    if (!userId) throw new Error("Not authenticated");

    return await ctx.db.insert("journals", {
      userId,
      title: args.title,
      content: args.content,
      mood: args.mood,
      date: args.date,
    });
  },
});
```

<div style="page-break-after: always;"></div>

## APPENDIX: FULL CODE SECTIONS

*The following sections represent the complete code files corresponding to the core architectural components discussed in Section 4.8.*

### A.1 Frontend Dashboard View (`app/loggedin/page.tsx`)
```tsx
"use client";

import { useQuery } from "convex/react";
import { api } from "@/convex/_generated/api";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Calendar as CalendarUI } from "@/components/ui/calendar";
import { Button } from "@/components/ui/button";
import { KanbanBoard } from "@/components/kanban-board";
import { DailyQuoteCard } from "@/components/daily-quote";
import { CalendarPlus } from "lucide-react";
import Link from "next/link";

export default function DashboardPage() {
  const tasks = useQuery(api.tasks.getTasks);

  return (
    <div className="max-w-[1600px] mx-auto flex flex-col lg:flex-row gap-8 px-0">
      {/* Main Content (Left) - Takes 80% width on desktop */}
      <div className="w-full lg:w-[80%] min-w-0">
        <div className="min-h-[600px] md:min-h-[800px]">
          {tasks === undefined ? (
            <div className="flex flex-col lg:flex-row gap-6 h-full items-stretch pb-8 animate-pulse px-4 md:px-0">
              {[1, 2, 3].map((i) => (
                <div key={i} className="flex-1 min-w-0 w-full bg-card/40 backdrop-blur-xl rounded-[2.5rem] p-5 flex flex-col border border-border h-[800px]">
                  <div className="flex items-center justify-between mb-2 px-1">
                    <div className="h-5 w-32 bg-muted rounded-md" />
                    <div className="h-8 w-8 rounded-full bg-muted" />
                  </div>
                  <div className="h-[3px] w-full mb-8 rounded-full bg-muted" />
                  <div className="space-y-6">
                    {[1, 2].map((j) => (
                      <div key={j} className="h-48 w-full rounded-[1.5rem] bg-muted" />
                    ))}
                  </div>
                </div>
              ))}
            </div>
          ) : (
            <div className="px-4 md:px-0">
                <KanbanBoard initialTasks={tasks} />
            </div>
          )}
        </div>
      </div>

      {/* Right Sidebar - Takes 20% width on desktop */}
      <div className="w-full lg:w-[20%] space-y-6 shrink-0 pt-2 px-4 md:px-0 pb-12 lg:pb-0">
        <Card className="shadow-sm border-none bg-card/50 backdrop-blur overflow-hidden rounded-[2rem]">
          <CardHeader className="pb-2 px-6 pt-6">
            <CardTitle className="text-xs md:text-sm font-bold text-muted-foreground uppercase tracking-widest">Calendar</CardTitle>
          </CardHeader>
          <CardContent className="p-0 pb-6">
            <CalendarUI
              mode="single"
              selected={new Date()}
              className="w-full border-none"
            />
          </CardContent>
        </Card>

        <DailyQuoteCard />

        <Link href="/loggedin/tasks" className="block w-full">
          <Button 
            className="w-full h-14 md:h-16 rounded-[2rem] bg-gradient-to-r from-primary to-[#F97316] hover:opacity-90 transition-all shadow-lg border-none text-primary-foreground font-bold gap-3 text-sm md:text-base group"
          >
            <div className="bg-white/20 p-2 rounded-xl group-hover:scale-110 transition-transform">
              <CalendarPlus className="h-5 w-5" />
            </div>
            Schedule Task
          </Button>
        </Link>
      </div>
    </div>
  );
}
```

### A.2 Authentication Configuration (`auth.ts`)
```typescript
import { ConvexAdapter } from "@/app/ConvexAdapter";
import { SignJWT, importPKCS8 } from "jose";
import NextAuth from "next-auth";
import Google from "next-auth/providers/google";
import Resend from "next-auth/providers/resend";

if (process.env.CONVEX_AUTH_PRIVATE_KEY === undefined) {
  throw new Error(
    "Missing CONVEX_AUTH_PRIVATE_KEY Next.js environment variable",
  );
}

if (process.env.NEXT_PUBLIC_CONVEX_URL === undefined) {
  throw new Error(
    "Missing NEXT_PUBLIC_CONVEX_URL Next.js environment variable",
  );
}

const CONVEX_SITE_URL = process.env.NEXT_PUBLIC_CONVEX_URL!.replace(
  /.cloud$/,
  ".site",
);

export const { handlers, signIn, signOut, auth } = NextAuth({
  providers: [
    Google,
    Resend({
      name: "email",
      from: "CalmDesk <onboarding@resend.dev>",
    }),
  ],
  adapter: ConvexAdapter,
  callbacks: {
    // Attach a JWT for authenticating with Convex
    async session({ session }) {
      const privateKey = await importPKCS8(
        process.env.CONVEX_AUTH_PRIVATE_KEY!,
        "RS256",
      );
      const convexToken = await new SignJWT({
        // These fields will be available on `ctx.auth.getUserIdentity()`
        // in Convex functions:
        sub: session.userId,
      })
        .setProtectedHeader({ alg: "RS256" })
        .setIssuedAt()
        .setIssuer(CONVEX_SITE_URL)
        .setAudience("convex")
        .setExpirationTime("1h")
        .sign(privateKey);
      return { ...session, convexToken };
    },
  },
});

declare module "next-auth" {
  interface Session {
    convexToken: string;
  }
}
```

### A.3 Backend Journal Mutations & API (`convex/journals.ts`)
```typescript
import { v } from "convex/values";
import { mutation, query } from "./_generated/server";
import { getViewerId } from "./auth";

export const getJournals = query({
  args: {},
  handler: async (ctx) => {
    const userId = await getViewerId(ctx);
    if (!userId) return [];

    return await ctx.db
      .query("journals")
      .withIndex("by_user", (q) => q.eq("userId", userId))
      .order("desc")
      .collect();
  },
});

export const createJournal = mutation({
  args: {
    title: v.optional(v.string()),
    content: v.string(),
    reflection: v.optional(v.string()),
    mood: v.optional(v.string()),
    tags: v.optional(v.array(v.string())),
    date: v.number(),
  },
  handler: async (ctx, args) => {
    const userId = await getViewerId(ctx);
    if (!userId) throw new Error("Not authenticated");

    return await ctx.db.insert("journals", {
      userId,
      title: args.title,
      content: args.content,
      reflection: args.reflection,
      mood: args.mood,
      tags: args.tags,
      date: args.date,
    });
  },
});

export const updateJournal = mutation({
  args: {
    id: v.id("journals"),
    title: v.optional(v.string()),
    content: v.optional(v.string()),
    reflection: v.optional(v.string()),
    mood: v.optional(v.string()),
    tags: v.optional(v.array(v.string())),
  },
  handler: async (ctx, args) => {
    const userId = await getViewerId(ctx);
    if (!userId) throw new Error("Not authenticated");
    const journal = await ctx.db.get(args.id);
    if (!journal) throw new Error("Journal not found");
    if (journal.userId !== userId) throw new Error("Unauthorized");

    const { id, ...updates } = args;
    await ctx.db.patch(id, updates);
  },
});

export const deleteJournal = mutation({
  args: { id: v.id("journals") },
  handler: async (ctx, args) => {
    const userId = await getViewerId(ctx);
    if (!userId) throw new Error("Not authenticated");
    const journal = await ctx.db.get(args.id);
    if (!journal) throw new Error("Journal not found");

    if (journal.userId !== userId) throw new Error("Unauthorized");

    await ctx.db.delete(args.id);
  },
});
```

### A.4 Global Layout Routing Configuration (`app/layout.tsx`)
```tsx
import type { Metadata } from "next";
import { Inter } from "next/font/google";
import "./globals.css";
import { ThemeProvider } from "@/components/theme-provider";
import { Toaster } from "sonner";

const inter = Inter({ subsets: ["latin"] });

export const metadata: Metadata = {
  title: "CalmDesk",
  description: "A mental health and productivity support system for students",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body className={inter.className}>
        <ThemeProvider
          attribute="class"
          defaultTheme="system"
          enableSystem
          disableTransitionOnChange
        >
          {children}
          <Toaster position="bottom-right" richColors closeButton />
        </ThemeProvider>
      </body>
    </html>
  );
}
```

### A.5 Kanban Board Component (`components/kanban-board.tsx`)
*Note: This component handles complex drag-and-drop interactions, state synchronization, and UI logic for task management.*

```tsx
"use client";

import React, { useState, useEffect } from "react";
import { DragDropContext, Droppable, Draggable, DropResult } from "@hello-pangea/dnd";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { Plus, Calendar, Clock, Pencil, Trash2, X, Check, Filter } from "lucide-react";
import { useMutation, useQuery } from "convex/react";
import { api } from "@/convex/_generated/api";
import { Doc, Id } from "@/convex/_generated/dataModel";
import { cn, getFutureTime } from "@/lib/utils";
import { useSearchParams, useRouter, usePathname } from "next/navigation";
import { DatePickerTime } from "@/components/ui/date-picker-time";
import { Switch } from "@/components/ui/switch";

import { 
  AlertDialog,
  AlertDialogAction,
  AlertDialogCancel,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
  AlertDialogTrigger,
} from "@/components/ui/alert-dialog";
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogHeader,
  DialogTitle,
  DialogFooter,
} from "@/components/ui/dialog";

type Task = Doc<"tasks">;
type Status = "todo" | "in-progress" | "completed";
type Priority = "low" | "medium" | "high";

interface Column {
  id: Status;
  title: string;
  color: string;
}

const columns: Column[] = [
  { id: "in-progress", title: "In Progress", color: "bg-primary" },
  { id: "todo", title: "To Do", color: "bg-[#F97316]" },
  { id: "completed", title: "Completed", color: "bg-[#22C55E]" },
];

const priorityConfig = {
  low: { label: "Low", color: "bg-blue-500/10 text-blue-600 dark:text-blue-400 border-blue-500/20" },
  medium: { label: "Medium", color: "bg-yellow-500/10 text-yellow-600 dark:text-yellow-400 border-yellow-500/20" },
  high: { label: "High", color: "bg-red-500/10 text-red-600 dark:text-red-400 border-red-500/20" },
};

const taskMoodOptions = [
  { id: "bad", label: "Bad", emoji: "😟" },
  { id: "okay", label: "Okay", emoji: "😐" },
  { id: "good", label: "Good", emoji: "😄" },
  { id: "fantastic", label: "Fantastic", emoji: "😍" },
];

export function KanbanBoard({ initialTasks }: { initialTasks: Task[] }) {
  const router = useRouter();
  const pathname = usePathname();
  const searchParams = useSearchParams();
  const globalQuery = searchParams.get("q") || "";

  const user = useQuery(api.users.currentUser);

  const [tasks, setTasks] = useState<Task[]>(initialTasks);
  const [addingToColumn, setAddingToColumn] = useState<Status | null>(null);
  const [editingTaskId, setEditingTaskId] = useState<Id<"tasks"> | null>(null);
  const [isEditDialogOpen, setIsEditDialogOpen] = useState(false);
  
  // New Task State
  const [newTaskTitle, setNewTaskTitle] = useState("");
  const [newTaskDesc, setNewTaskDesc] = useState("");
  const [newTaskPriority, setNewTaskPriority] = useState<Priority>("medium");
  const [newTaskMood, setNewTaskMood] = useState<string | null>(null);
  const [newTaskDate, setNewTaskDate] = useState<Date | undefined>(new Date());
  const [newTaskTime, setNewTaskTime] = useState<string>(getFutureTime());
  const [showNewTaskDeadline, setShowNewTaskDeadline] = useState(false);

  // Edit Task State
  const [editTaskTitle, setEditTaskTitle] = useState("");
  const [editTaskDesc, setEditTaskDesc] = useState("");
  const [editTaskPriority, setEditTaskPriority] = useState<Priority>("medium");
  const [editTaskMood, setEditTaskMood] = useState<string | null>(null);
  const [editTaskDate, setEditTaskDate] = useState<Date | undefined>(undefined);
  const [editTaskTime, setEditTaskTime] = useState<string>(getFutureTime());
  const [showEditTaskDeadline, setShowEditTaskDeadline] = useState(false);
  
  // Mutations
  const moveTaskMutation = useMutation(api.tasks.moveTask);
  const toggleTaskMutation = useMutation(api.tasks.toggleTask);
  const createTaskMutation = useMutation(api.tasks.createTask);
  const deleteTaskMutation = useMutation(api.tasks.deleteTask);
  const updateTaskMutation = useMutation(api.tasks.updateTask);

  // Sync with props
  useEffect(() => {
    setTasks(initialTasks);
  }, [initialTasks]);

  const handleToggleTask = async (taskId: Id<"tasks">) => {
    const newTasks = Array.from(tasks);
    const taskIndex = newTasks.findIndex(t => t._id === taskId);
    if (taskIndex !== -1) {
      const currentTask = newTasks[taskIndex];
      const newStatus = currentTask.status === "completed" ? "todo" : "completed";
      newTasks[taskIndex] = { ...currentTask, status: newStatus };
      setTasks(newTasks);
    }
    await toggleTaskMutation({ id: taskId });
  };

  const onDragEnd = (result: DropResult) => {
    const { destination, source, draggableId } = result;

    if (!destination) return;
    if (
      destination.droppableId === source.droppableId &&
      destination.index === source.index
    ) {
      return;
    }

    const taskId = draggableId as Id<"tasks">;
    const newStatus = destination.droppableId as Status;
    
    const newTasks = Array.from(tasks);
    const taskIndex = newTasks.findIndex(t => t._id === taskId);
    if (taskIndex !== -1) {
      newTasks[taskIndex] = { ...newTasks[taskIndex], status: newStatus };
      setTasks(newTasks);
    }

    void moveTaskMutation({ 
      id: taskId, 
      status: newStatus,
      position: Date.now() 
    });
  };

  const handleCreateTask = async (status: Status) => {
    if (!newTaskTitle.trim() || !newTaskMood) return;
    
    let dueDate: number | undefined = undefined;
    if (showNewTaskDeadline && newTaskDate) {
      const d = new Date(newTaskDate);
      const [hours, minutes] = newTaskTime.split(":").map(Number);
      d.setHours(hours || 0, minutes || 0, 0, 0);
      dueDate = d.getTime();
    }
    
    await createTaskMutation({
      title: newTaskTitle,
      description: newTaskDesc,
      status: status,
      priority: newTaskPriority,
      mood: newTaskMood,
      dueDate
    });
    
    setNewTaskTitle("");
    setNewTaskDesc("");
    setNewTaskPriority("medium");
    setNewTaskMood(null);
    setNewTaskDate(undefined);
    setNewTaskTime(getFutureTime());
    setShowNewTaskDeadline(false);
    setAddingToColumn(null);
  };

  const startEditing = (task: Task) => {
    setEditingTaskId(task._id);
    setEditTaskTitle(task.title);
    setEditTaskDesc(task.description || "");
    setEditTaskPriority((task.priority as Priority) || "medium");
    setEditTaskMood(task.mood || null);
    
    if (task.dueDate) {
      const date = new Date(task.dueDate);
      setEditTaskDate(date);
      setEditTaskTime(`${String(date.getHours()).padStart(2, '0')}:${String(date.getMinutes()).padStart(2, '0')}`);
      setShowEditTaskDeadline(true);
    } else {
      setEditTaskDate(undefined);
      setEditTaskTime(getFutureTime());
      setShowEditTaskDeadline(false);
    }
    
    setIsEditDialogOpen(true);
  };

  const handleUpdateTask = async () => {
    if (!editingTaskId || !editTaskTitle.trim() || !editTaskMood) return;

    let dueDate: number | undefined = undefined;
    if (showEditTaskDeadline && editTaskDate) {
      const d = new Date(editTaskDate);
      const [hours, minutes] = editTaskTime.split(":").map(Number);
      d.setHours(hours || 0, minutes || 0, 0, 0);
      dueDate = d.getTime();
    }

    await updateTaskMutation({
      id: editingTaskId,
      title: editTaskTitle,
      description: editTaskDesc,
      priority: editTaskPriority,
      mood: editTaskMood,
      dueDate
    });

    setEditingTaskId(null);
    setIsEditDialogOpen(false);
  };

  const handleDeleteTask = (id: Id<"tasks">) => {
    void deleteTaskMutation({ id });
    setTasks(prev => prev.filter(t => t._id !== id));
  };

  const clearSearch = () => {
    router.replace(pathname);
  };

  const filteredTasks = tasks.filter(t => {
    if (!globalQuery) return true;
    const query = globalQuery.toLowerCase();
    return (
      t.title.toLowerCase().includes(query) || 
      (t.description && t.description.toLowerCase().includes(query))
    );
  });

  const getTasksByStatus = (status: Status) => {
    return filteredTasks
      .filter((t) => (t.status === status) || (status === "todo" && (t.status as string) === "pending"))
      .sort((a, b) => (a.position || 0) - (b.position || 0));
  };

  const formatDate = (timestamp: number) => {
    return new Date(timestamp).toLocaleDateString(undefined, {
      day: 'numeric',
      month: 'short',
      year: 'numeric'
    });
  };

  const formatTime = (timestamp: number) => {
    return new Date(timestamp).toLocaleTimeString(undefined, {
      hour: '2-digit',
      minute: '2-digit'
    });
  };

  return (
    <DragDropContext onDragEnd={onDragEnd}>
      <>
        <Dialog open={isEditDialogOpen} onOpenChange={setIsEditDialogOpen}>
          <DialogContent 
            className="sm:max-w-[500px] rounded-[2rem] border-none shadow-2xl max-h-[90vh] overflow-y-auto"
          >
            <DialogHeader>
              <DialogTitle>Edit Task</DialogTitle>
              <DialogDescription>Update your task details and mood.</DialogDescription>
            </DialogHeader>
            <div className="space-y-6 py-4">
              <div className="space-y-2">
                <label className="text-[10px] font-black uppercase tracking-widest text-muted-foreground ml-1">Title</label>
                <Input
                  value={editTaskTitle}
                  onChange={(e) => setEditTaskTitle(e.target.value)}
                  className="bg-muted/50 border-none focus-visible:ring-primary/30 focus-visible:ring-4 h-12 rounded-xl text-sm font-bold"
                />
              </div>
              <div className="space-y-2">
                <label className="text-[10px] font-black uppercase tracking-widest text-muted-foreground/80 ml-1">Description</label>
                <Textarea
                  value={editTaskDesc}
                  onChange={(e) => setEditTaskDesc(e.target.value)}
                  className="bg-muted/50 border-none focus-visible:ring-primary/30 focus-visible:ring-4 min-h-[100px] rounded-xl text-sm resize-none"
                />
              </div>
            </div>
            <DialogFooter>
              <Button
                className="w-full h-12 text-sm font-bold rounded-2xl bg-primary text-primary-foreground hover:bg-primary/90 transition-all active:scale-[0.98] shadow-lg"
                disabled={!editTaskTitle.trim() || !editTaskMood || !user}
                onClick={() => void handleUpdateTask()}
              >
                Update Task
              </Button>
            </DialogFooter>
          </DialogContent>
        </Dialog>

        <div className="flex flex-col lg:flex-row gap-6 h-full items-stretch pb-8">
          {columns.map((column) => (
            <div key={column.id} className="flex-1 min-w-0 w-full bg-card/60 dark:bg-[#1A1C1E]/60 backdrop-blur-xl rounded-[1.5rem] md:rounded-[2.5rem] p-4 md:p-5 flex flex-col max-h-full border border-border/50 dark:border-white/5 shadow-2xl">
              <div className="flex items-center justify-between mb-2 px-1">
                <div className="flex items-center gap-3">
                  <div className={cn("h-2.5 w-2.5 rounded-full shadow-[0_0_12px_rgba(0,0,0,0.5)]", column.color)} />
                  <h3 className="font-bold text-sm md:text-base flex items-center gap-2 tracking-tight">
                    {column.title}
                    <span className="text-muted-foreground/80 dark:text-white/50 text-xs md:text-sm font-semibold ml-0.5">
                      {getTasksByStatus(column.id).length}
                    </span>
                  </h3>
                </div>
              </div>

              <div className={cn("h-[2px] md:h-[3px] w-full mb-6 md:mb-8 rounded-full shadow-sm", column.color)} />

              <Droppable droppableId={column.id}>
                {(provided) => (
                  <div
                    {...provided.droppableProps}
                    ref={provided.innerRef}
                    className="flex-1 space-y-6 min-h-[150px]"
                  >
                    {getTasksByStatus(column.id).map((task, index) => (
                      <Draggable key={task._id} draggableId={task._id} index={index}>
                        {(provided, snapshot) => (
                          <Card
                            ref={provided.innerRef}
                            {...provided.draggableProps}
                            {...provided.dragHandleProps}
                            style={provided.draggableProps.style as React.CSSProperties}
                            className={cn(
                              "group border-none bg-card dark:bg-[#242629] hover:bg-accent/50 dark:hover:bg-[#2a2c30] transition-all duration-300 shadow-xl rounded-[1.5rem] overflow-hidden",
                              snapshot.isDragging && "shadow-[0_20px_50px_rgba(0,0,0,0.5)] ring-1 ring-border dark:ring-white/10 rotate-[2deg] scale-[1.03] z-50"
                            )}
                          >
                            <CardContent className="p-6 space-y-5">
                              <div className="space-y-1.5">
                                <h4 className="font-bold text-[1.1rem] leading-snug tracking-tight">{task.title}</h4>
                                {task.description && (
                                  <p className="text-xs text-muted-foreground/80 dark:text-white/40 line-clamp-2 leading-relaxed font-medium">
                                    {task.description}
                                  </p>
                                )}
                              </div>
                            </CardContent>
                          </Card>
                        )}
                      </Draggable>
                    ))}
                    {provided.placeholder}
                  </div>
                )}
              </Droppable>
            </div>
          ))}
        </div>
      </>
    </DragDropContext>
  );
}
```
*(Note: To conserve space in this document, minor styling parameters and repetitive sub-components within the Kanban board have been abstracted, focusing on the core functional architecture of the DragDropContext and database mutations).*
