```C#
using System;
using System.Collections.Generic;
using System.IO;
using System.Text;
using System.Threading;

namespace Warcraft3.Linq
{
    #region [    W3Object ( TYPE / DEFINITION / MODIFICATION )    ]
    public enum W3ObjectType
    {
        /// <summary>
        /// '손상된 데이터', 또는 '미정'을 의미하는 키워드
        /// </summary>
        Unknown,
        /// <summary>
        /// war3map.w3u
        /// </summary>
        Units,
        /// <summary>
        /// war3map.w3t
        /// </summary>
        Items,
        /// <summary>
        /// war3map.w3a
        /// </summary>
        Abilities,
        /// <summary>
        /// war3map.w3b
        /// </summary>
        Destructables,
        /// <summary>
        /// war3map.w3d
        /// </summary>
        Doodads,
        /// <summary>
        /// war3map.w3q
        /// </summary>
        Upgrades,
        /// <summary>
        /// war3map.w3h
        /// </summary>
        Buffs,
    }
    public class W3Object
    {
        /// <summary>
        /// 해당 파일이 작성된 버전. Warcraft III : Reign of Chaos, Warcraft III : The Frozen Throne
        /// </summary>
        public int Version;
        /// <summary>
        /// <see cref="W3ObjectReader"/>와 <see cref="W3ObjectReader"/>에 의해 파일로 작성되거나 불러오는 규칙을 정의합니다.
        /// </summary>
        public W3ObjectType KnownType;

        public List<W3ObjectDefinition> OriginalDefinitions = new List<W3ObjectDefinition>();
        public List<W3ObjectDefinition> CustomDefinitions = new List<W3ObjectDefinition>();

        public override string ToString()
        {
            return $"버전: {Version}, 수정된 오브젝트 데이터 ({OriginalDefinitions.Count}/{CustomDefinitions.Count})";
        }
    }
    public class W3ObjectDefinition
    {
        public char[] OriginalObjectId;
        public char[] CustomObjectId;

        public Dictionary<string,W3ObjectModification> Modifications = new Dictionary<string,W3ObjectModification>();
        public override string ToString()
        {
            return $"{String.Concat(OriginalObjectId)}:{String.Concat(CustomObjectId)} 수정 사항 {Modifications.Count}개";
        }
        W3ObjectModification Add(string modificationId, int level, int column, W3ObjectModificationType type)
        {
            var mod = Find(modificationId, level, column);
            if (mod == null)
            {
                mod = new W3ObjectModification();
                mod.Id = new char[4];
                mod.Id[0] = modificationId[0];
                mod.Id[1] = modificationId[1];
                mod.Id[2] = modificationId[2];
                mod.Id[3] = modificationId[3];
                mod.Type = type;
                Modifications.Add($"{modificationId}[{column},{level}]", mod);
            }
            return mod;
        }
        public W3ObjectModification Find(string modificationId, int level = 0, int column = 0)
        {
            var keyWord = $"{modificationId}[{column},{level}]";
            if (Modifications.ContainsKey(keyWord))
                return Modifications[keyWord];
            return null;
        }
        public void Modify(string modificationId, int level, int column, W3ObjectModificationType type, object value)
        {
            var mod = Add(modificationId, level, column, type);
            mod.Value = value;
        }
        public void Modify(string modificationId, int level, int column, string value) => Modify(modificationId, level, column, W3ObjectModificationType.String, value);
        public void Modify(string modificationId, int level, int column, float value) => Modify(modificationId, level, column, W3ObjectModificationType.Real, value);
        public void Modify(string modificationId, int level, int column, int value) => Modify(modificationId, level, column, W3ObjectModificationType.Integer, value);
        public void Modify(string modificationId, string value) => Modify(modificationId, 0, 0, W3ObjectModificationType.String, value);
        public void Modify(string modificationId, float value) => Modify(modificationId, 0, 0, W3ObjectModificationType.Real, value);
        public void Modify(string modificationId, int value) => Modify(modificationId, 0, 0, W3ObjectModificationType.Integer,value);
        public void Modify(W3ObjectModification modification) => Modify(string.Concat(modification.Id), modification.Level, modification.Column, modification.Type, modification.Value);
    }
    public enum W3ObjectModificationType : int
    {
        Unknown = -1,
        Integer = 0,
        Real = 1,
        Unreal = 2,
        String = 3,
    }
    public class W3ObjectModification
    {
        public char[] Id;
        public W3ObjectModificationType Type;
        public object Value;

        public int Level;
        public int Column;
        public override string ToString()
        {
            switch (Type)
            {
                case W3ObjectModificationType.Integer:
                case W3ObjectModificationType.Real:
                case W3ObjectModificationType.Unreal:
                    return $"[{String.Concat(Id)}],[{Column},{Level}]: {Value}";
                case W3ObjectModificationType.String:
                    return $"[{String.Concat(Id)}],[{Column},{Level}]: \"{Value}\"";
                default:
                    return "[UNKNOWN]";
            }
        }
    }
    #endregion
    #region [    READER    ]
    public partial class W3ObjectReader
    {
        /// <summary>
        /// <see cref="W3ObjectReader"/>의 <see cref="Read"/> 또는 <see cref="ReadAsync"/> 작업 규칙을 결정합니다
        /// </summary>
        public W3ObjectType Type
        {
            get { return m_type; }
            set
            {
                if (IsBusy)
                    throw new InvalidOperationException($"{this}의 IsBusy가 true 였습니다.");
                m_type = value;
            }
        }
        private volatile W3ObjectType m_type = W3ObjectType.Unknown;
        /// <summary>
        /// <see cref="W3ObjectReader"/>가 작업 중일 경우 true, 작업 중이 아닐 경우 false
        /// </summary>
        public bool IsBusy { get; private set; } = false;
        /// <summary>
        /// <see cref="W3ObjectReader"/>의 <see cref="Read"/> 또는 <see cref="ReadAsync"/> 작업 대상 <see cref="FileName"/>
        /// </summary>
        public string FileName
        {
            get { return m_fileName; }
            set
            {
                if (IsBusy)
                    throw new InvalidOperationException($"{this}의 IsBusy가 true 였습니다.");
                m_fileName = value;
                m_fileStream = null;
            }
        }
        /// <summary>
        /// <see cref="W3ObjectReader"/>의 <see cref="Read"/> 또는 <see cref="ReadAsync"/> 작업 대상 <see cref="System.IO.FileStream"/>
        /// </summary>
        public FileStream FileStream
        {
            get { return m_fileStream; }
            set
            {
                if (IsBusy)
                    throw new InvalidOperationException($"{this}의 IsBusy가 true 였습니다.");
                m_fileName = string.Empty;
                m_fileStream = value;
            }
        }
        protected volatile string m_fileName = string.Empty;
        protected volatile FileStream m_fileStream = null;
        /// <summary>
        /// <see cref="W3ObjectReader"/>가 <see cref="Read"/> 또는 <see cref="ReadAsync"/> 한 <see cref="W3Object"/> 결과물
        /// </summary>
        public W3Object W3Object { get; private set; } = null;
        /// <summary>
        /// 파일을 동기적으로 읽어들입니다. <see cref="Read"/>의 실행이 끝날 때까지 기다립니다.
        /// </summary>
        /// <exception cref="InvalidOperationException">
        public W3Object Read()
        {
            if (IsBusy)
                throw new InvalidOperationException($"{this}의 IsBusy가 true 였습니다.");
            if (m_type == W3ObjectType.Unknown)
                throw new InvalidOperationException($"{this}의 Type가 W3ObjectType.Unknown 였습니다.");
            IsBusy = true;
            W3Object objectData = null;
            var fileName = m_fileName;
            var stream = m_fileStream;
            var isFileMode = (stream == null);
            if (isFileMode)
                stream = new FileStream(fileName, FileMode.Open, FileAccess.Read);
            ReadAlgorithm(ref objectData, stream, m_type);
            if (isFileMode)
                stream.Close();
            W3Object = objectData;
            IsBusy = false;
            return W3Object;
        }
        /// <summary>
        /// 파일을 비동기적으로 읽어들입니다. <see cref="ReadAsync"/>의 실행이 끝나면 <see cref="IsBusy"/>가 false로 변경됩니다.
        /// </summary>
        /// <exception cref="InvalidOperationException">
        public void ReadAsync()
        {
            if (IsBusy)
                throw new InvalidOperationException($"{this}의 IsBusy가 true 였습니다.");
            if (m_type == W3ObjectType.Unknown)
                throw new InvalidOperationException($"{this}의 Type가 W3ObjectType.Unknown 였습니다.");
            IsBusy = true;
            Thread thread = new Thread(new ThreadStart(ReadAsyncAlgorithm));
            thread.Start();
        }

        private void ReadAsyncAlgorithm()
        {
            W3Object objectData = null;
            var fileName = m_fileName;
            var stream = m_fileStream;
            var isFileMode = (stream == null);
            if (isFileMode)
                stream = new FileStream(fileName, FileMode.Open, FileAccess.Read);
            ReadAlgorithm(ref objectData, stream, m_type);
            if (isFileMode)
                stream.Close();
            W3Object = objectData;
            IsBusy = false;
        }
        // 실제 Read 알고리즘
        private void ReadAlgorithm(ref W3Object targetObjectData, FileStream fileStream, W3ObjectType type)
        {
            try
            {
                // 사전 설정
                var objectBase = new W3Object();
                objectBase.KnownType = type;
                // 오브젝트 파일 버전
                objectBase.Version = PrimitiveReader.ReadInt32(fileStream);
                // 원본 오브젝트 데이터 테이블
                TableReader.ReadTable(TableType.OriginalTable, type, ref objectBase, fileStream);
                // 사용자 정의 오브젝트 데이터 테이블
                TableReader.ReadTable(TableType.CustomTable, type, ref objectBase, fileStream);
                // 작업 종료
                targetObjectData = objectBase;
            }
            catch
            {
                targetObjectData = null;
            }
        }
    }
    partial class W3ObjectReader
    {
        enum TableType { OriginalTable, CustomTable }
        static class PrimitiveReader
        {
            public static int ReadInt32(FileStream fs)
            {
                byte[] bytes = new byte[4];
                if (fs.Read(bytes, 0, 4) < 4)
                    throw new IOException("파일의 끝을 초과했습니다");
                return (int)bytes[0] + ((int)bytes[1] << 8) + ((int)bytes[2] << 16) + ((int)bytes[3] << 24);
            }
            public static char[] ReadObjectId(FileStream fs)
            {
                byte[] bytes = new byte[4];
                if (fs.Read(bytes, 0, 4) < 4)
                    throw new IOException("파일의 끝을 초과했습니다");
                return Encoding.UTF8.GetChars(bytes);
            }
            public static float ReadSingle(FileStream fs)
            {
                byte[] bytes = new byte[4];
                if (fs.Read(bytes, 0, 4) < 4)
                    throw new IOException("파일의 끝을 초과했습니다");
                return BitConverter.ToSingle(bytes, 0);
            }
            public static string ReadString(FileStream fs)
            {
                Queue<byte> queue = new Queue<byte>();
                int elem;
                do
                {
                    elem = fs.ReadByte();
                    if (elem < 0)
                        throw new IOException("문자열의 끝이 없습니다");
                    if (elem == 0)
                        break;
                    queue.Enqueue((byte)elem);
                } while (true);
                if (queue.Count == 0)
                    return "";
                byte[] bytes = queue.ToArray();
                return Encoding.UTF8.GetString(bytes);
            }
        }
        static class TableReader
        {
            public static void ReadTable(TableType tableType, W3ObjectType type, ref W3Object objectBase, FileStream fs)
            {
                var isOriginalTable = (tableType == TableType.OriginalTable);
                var tableModifications = PrimitiveReader.ReadInt32(fs);
                for (var i = 0; i < tableModifications; i++)
                {
                    var objectDefinition = new W3ObjectDefinition();

                    objectDefinition.OriginalObjectId = PrimitiveReader.ReadObjectId(fs);
                    objectDefinition.CustomObjectId = PrimitiveReader.ReadObjectId(fs);

                    var modificationCount = PrimitiveReader.ReadInt32(fs);

                    for (var j = 0; j < modificationCount; j++)
                    {
                        var modification = new W3ObjectModification();

                        modification.Id = PrimitiveReader.ReadObjectId(fs);
                        modification.Type = (W3ObjectModificationType)PrimitiveReader.ReadInt32(fs);

                        switch (type)
                        {
                            case W3ObjectType.Doodads:
                            case W3ObjectType.Abilities:
                            case W3ObjectType.Upgrades:
                                modification.Level = PrimitiveReader.ReadInt32(fs);
                                modification.Column = PrimitiveReader.ReadInt32(fs);
                                break;
                            default:
                                modification.Level = 0;
                                modification.Column = 0;
                                break;
                        }

                        switch (modification.Type)
                        {
                            case W3ObjectModificationType.Integer:
                                modification.Value = PrimitiveReader.ReadInt32(fs);
                                break;
                            case W3ObjectModificationType.Real:
                            case W3ObjectModificationType.Unreal:
                                modification.Value = PrimitiveReader.ReadSingle(fs);
                                break;
                            default: // == case W3ObjectModificationType.String:
                                modification.Value = PrimitiveReader.ReadString(fs);
                                break;
                        }

                        if (isOriginalTable)
                            PrimitiveReader.ReadInt32(fs);
                        else
                            PrimitiveReader.ReadObjectId(fs);

                        objectDefinition.Modify(modification);
                    }
                    if (isOriginalTable)
                        objectBase.OriginalDefinitions.Add(objectDefinition);
                    else
                        objectBase.CustomDefinitions.Add(objectDefinition);
                }
            }
        }
    }
    #endregion
    #region [    WRITER    ]
    public partial class W3ObjectWriter
    {
        /// <summary>
        /// <see cref="W3ObjectWriter"/>의 <see cref="Write"/> 또는 <see cref="WriteAsync"/> 작업 규칙을 결정합니다
        /// </summary>
        public W3ObjectType Type
        {
            get { return m_type; }
            set
            {
                if (IsBusy)
                    throw new InvalidOperationException($"{this}의 IsBusy가 true 였습니다.");
                m_type = value;
            }
        }
        private volatile W3ObjectType m_type = W3ObjectType.Unknown;
        /// <summary>
        /// <see cref="W3ObjectWriter"/>가 작업 중일 경우 true, 작업 중이 아닐 경우 false
        /// </summary>
        public bool IsBusy { get; private set; } = false;
        /// <summary>
        /// <see cref="W3ObjectWriter"/>의 <see cref="Write"/> 또는 <see cref="WriteAsync"/> 작업 대상 <see cref="FileName"/>
        /// </summary>
        public string FileName
        {
            get { return m_fileName; }
            set
            {
                if (IsBusy)
                    throw new InvalidOperationException($"{this}의 IsBusy가 true 였습니다.");
                m_fileName = value;
                m_fileStream = null;
            }
        }
        /// <summary>
        /// <see cref="W3ObjectWriter"/>의 <see cref="Write"/> 또는 <see cref="WriteAsync"/> 작업 대상 <see cref="System.IO.FileStream"/>
        /// </summary>
        public FileStream FileStream
        {
            get { return m_fileStream; }
            set
            {
                if (IsBusy)
                    throw new InvalidOperationException($"{this}의 IsBusy가 true 였습니다.");
                m_fileName = string.Empty;
                m_fileStream = value;
            }
        }
        protected volatile string m_fileName = string.Empty;
        protected volatile FileStream m_fileStream = null;
        /// <summary>
        /// <see cref="W3ObjectWriter"/>가 <see cref="Write"/> 또는 <see cref="WriteAsync"/> 할 <see cref="W3Object"/>
        /// </summary>
        public W3Object W3Object
        {
            get { return m_w3Object; }
            set
            {
                if (IsBusy)
                    throw new InvalidOperationException($"{this}의 IsBusy가 true 였습니다.");
                m_w3Object = value;
                if (m_w3Object == null)
                    return;
                if (Type == W3ObjectType.Unknown)
                    Type = W3Object.KnownType;
            }
        }
        private W3Object m_w3Object = null;
        /// <summary>
        /// 파일을 동기적으로 작성합입니다. <see cref="Write"/>의 실행이 끝날 때까지 기다립니다.
        /// </summary>
        /// <exception cref="InvalidOperationException">
        public void Write()
        {
            if (IsBusy)
                throw new InvalidOperationException($"{this}의 IsBusy가 true 였습니다.");
            if (W3Object == null)
                throw new InvalidOperationException($"{this}의 W3Object가 null 였습니다.");
            if (m_type == W3ObjectType.Unknown && m_w3Object.KnownType == W3ObjectType.Unknown)
                throw new InvalidOperationException($"{this}의 Type가 W3ObjectType.Unknown 였습니다.");
            IsBusy = true;
            var objectData = m_w3Object;
            var fileName = m_fileName;
            var stream = m_fileStream;
            var isFileMode = (stream == null);
            if (isFileMode)
                stream = new FileStream(fileName, FileMode.Create, FileAccess.Write);
            WriteAlgorithm(ref objectData, stream, (m_type == W3ObjectType.Unknown) ? objectData.KnownType : m_type);
            if (isFileMode)
                stream.Close();
            IsBusy = false;
        }
        /// <summary>
        /// 파일을 비동기적으로 작성합니다. <see cref="WriteAsync"/>의 실행이 끝나면 <see cref="IsBusy"/>가 false로 변경됩니다.
        /// </summary>
        /// <exception cref="InvalidOperationException">
        public void WriteAsync()
        {
            if (IsBusy)
                throw new InvalidOperationException($"{this}의 IsBusy가 true 였습니다.");
            if (m_w3Object == null)
                throw new InvalidOperationException($"{this}의 W3Object가 null 였습니다.");
            if (m_type == W3ObjectType.Unknown && m_w3Object.KnownType == W3ObjectType.Unknown)
                throw new InvalidOperationException($"{this}의 Type가 W3ObjectType.Unknown 였습니다.");
            IsBusy = true;
            Thread thread = new Thread(new ThreadStart(WriteAsyncAlgorithm));
            thread.Start();
        }

        private void WriteAsyncAlgorithm()
        {
            var objectData = m_w3Object;
            var fileName = m_fileName;
            var stream = m_fileStream;
            var isFileMode = (stream == null);
            if (isFileMode)
                stream = new FileStream(fileName, FileMode.Create, FileAccess.Write);
            WriteAlgorithm(ref objectData, stream, (m_type == W3ObjectType.Unknown) ? objectData.KnownType : m_type);
            if (isFileMode)
                stream.Close();
            IsBusy = false;
        }
        // 실제 Read 알고리즘
        private void WriteAlgorithm(ref W3Object targetObjectData, FileStream fileStream, W3ObjectType type)
        {
            try
            {
                // 사전 설정
                var objectBase = targetObjectData;
                // 오브젝트 파일 버전
                PrimitiveWriter.WriteInt32(fileStream, objectBase.Version);
                // 원본 오브젝트 데이터 테이블
                TableWriter.WriteTable(TableType.OriginalTable, type, ref objectBase, fileStream);
                // 사용자 정의 오브젝트 데이터 테이블
                TableWriter.WriteTable(TableType.CustomTable, type, ref objectBase, fileStream);
                // 작업 종료
            }
            catch
            {
                /* Do Nothing */
            }
        }
    }
    partial class W3ObjectWriter
    {
        enum TableType { OriginalTable, CustomTable }
        static class PrimitiveWriter
        {
            public static void WriteInt32(FileStream fs, Int32 value)
            {
                byte[] bytes = new byte[4]
                {
                (byte)value,
                (byte)(value >> 8),
                (byte)(value >> 16),
                (byte)(value >> 24)
                };
                fs.Write(bytes, 0, 4);
            }
            public static void WriteObjectId(FileStream fs, char[] toWrite)
            {
                byte[] bytes = Encoding.UTF8.GetBytes(toWrite);
                if (bytes.Length > 0)
                    fs.Write(bytes, 0, bytes.Length);
            }
            public static void WriteSingle(FileStream fs, float single)
            {
                byte[] bytes = BitConverter.GetBytes(single);
                if (bytes.Length > 0)
                    fs.Write(bytes, 0, bytes.Length);
            }
            public static void WriteString(FileStream fs, string value)
            {
                byte[] bytes = System.Text.Encoding.UTF8.GetBytes(value);
                if (bytes.Length > 0)
                    fs.Write(bytes, 0, bytes.Length);
                fs.WriteByte((byte)'\0');
            }
        }
        static class TableWriter
        {
            public static void WriteTable(TableType tableType, W3ObjectType type, ref W3Object objectBase, FileStream fs)
            {
                var isOriginalTable = (tableType == TableType.OriginalTable);
                List<W3ObjectDefinition> definitions = (isOriginalTable) ? objectBase.OriginalDefinitions : objectBase.CustomDefinitions;

                PrimitiveWriter.WriteInt32(fs, definitions.Count);
                foreach (var obj in definitions)
                {

                    PrimitiveWriter.WriteObjectId(fs, obj.OriginalObjectId);
                    if (isOriginalTable)
                        PrimitiveWriter.WriteInt32(fs, 0);
                    else
                        PrimitiveWriter.WriteObjectId(fs, obj.CustomObjectId);

                    PrimitiveWriter.WriteInt32(fs, obj.Modifications.Count);
                    foreach (var tuple in obj.Modifications)
                    {
                        var mod = tuple.Value;
                        PrimitiveWriter.WriteObjectId(fs, mod.Id);

                        PrimitiveWriter.WriteInt32(fs, (int)mod.Type);

                        switch (type)
                        {
                            case W3ObjectType.Doodads:
                            case W3ObjectType.Abilities:
                            case W3ObjectType.Upgrades:
                                PrimitiveWriter.WriteInt32(fs, mod.Level);
                                PrimitiveWriter.WriteInt32(fs, mod.Column);
                                break;
                        }

                        switch (mod.Type)
                        {
                            case W3ObjectModificationType.Integer:
                                PrimitiveWriter.WriteInt32(fs, (int)mod.Value);
                                break;
                            case W3ObjectModificationType.Real:
                            case W3ObjectModificationType.Unreal:
                                PrimitiveWriter.WriteSingle(fs, (float)mod.Value);
                                break;
                            case W3ObjectModificationType.String:
                                PrimitiveWriter.WriteString(fs, (string)mod.Value);
                                break;
                        }

                        if (isOriginalTable)
                            PrimitiveWriter.WriteObjectId(fs, obj.OriginalObjectId);
                        else
                            PrimitiveWriter.WriteInt32(fs, 0);
                    }
                }
            }
        }
    }
    #endregion
}

```