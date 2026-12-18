<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rprfjjb2t.css';
import '../../css/h/hik6v8b5h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rprfjjb2t"/><line x1="12" x2="12" y1="14" y2="8.5"/><path class="hik6v8b5h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:houseplant" {...props}></Icon>
