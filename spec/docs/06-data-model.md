# Modelo de datos

## Contrato curricular
```ts
type EditorialStatus = 'draft' | 'review' | 'approved';
type Subject = 'geography' | 'history' | 'integrated';
interface SourceRef {
  id: string; title: string; publisher?: string; year?: number;
  isbn?: string; page?: string; section?: string; locatorNote?: string;
}
interface CurriculumItem {
  id: string; title: string; subject: Subject; unitId: string;
  learningObjectives: string[]; sourceRefs: SourceRef[];
  editorialStatus: EditorialStatus; reviewedBy?: string;
  reviewedAt?: string; contentVersion: string;
}
interface Mission extends CurriculumItem {
  synopsis: string; estimatedMinutes: number; difficulty: 1|2|3;
  activities: Activity[]; completionRule: CompletionRule;
  rewards: string[]; requiredAssets: string[];
}
```

## Actividades
```ts
type Activity =
 | { type:'single-choice'; prompt:string; options:{id:string;label:string}[]; correctOptionId:string; explanation:string }
 | { type:'true-false'; prompt:string; answer:boolean; explanation:string }
 | { type:'matching'; prompt:string; pairs:{left:string;right:string}[] }
 | { type:'ordering'; prompt:string; items:string[]; correctOrder:number[] }
 | { type:'fill-blank'; prompt:string; acceptedAnswers:string[]; explanation:string }
 | { type:'map-location'; prompt:string; mapId:string; targetId:string; tolerance?:number };
```

## Catálogo inicial
Los datos iniciales incluyen estructura y fixtures de demostración, no cobertura curricular completa. No añadir fechas o localizaciones exactas si no están respaldadas. Para mapa de demostración usar `mapAccuracy: "schematic"`.

## Compatibilidad
Cada paquete define `schemaVersion`; la app debe rechazar versiones mayores desconocidas y conservar progreso cuando se actualice contenido.
