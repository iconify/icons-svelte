<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jyru-qb_q.css';
import '../../css/w/w-8gjwb8u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jyru-qb_q"/><line x1="9" x2="15" y1="9.5" y2="9.5"/><path class="w-8gjwb8u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:jackhammer" {...props}></Icon>
