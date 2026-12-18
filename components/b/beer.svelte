<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lexljhb_k.css';
import '../../css/t/t1hbcwbsk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lexljhb_k"/><path class="t1hbcwbsk"/><line x1="5" x2="16" y1="9.5" y2="9.5"/><line x1="8.5" x2="8.5" y1="13" y2="17.5"/><line x1="12.5" x2="12.5" y1="13" y2="17.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:beer" {...props}></Icon>
