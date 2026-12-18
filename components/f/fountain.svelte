<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/llak8r6vj.css';
import '../../css/p/p5p6bjoyt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="llak8r6vj"/><line x1="12" x2="12" y1="12" y2="16"/><line x1="12" x2="12" y1="9.5" y2="4.5"/><path class="p5p6bjoyt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:fountain" {...props}></Icon>
