<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/ep6_1obbs.css';
import '../../css/t/t4ztcw-bw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ep6_1obbs"/><line x1="6.25" x2="17.75" y1="8.5" y2="8.5"/><path class="t4ztcw-bw"/><line x1="12" x2="12" y1="12" y2="15.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hair-clipper" {...props}></Icon>
