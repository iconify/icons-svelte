<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bhgkr2q1e.css';
import '../../css/l/lgdgcxb8h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bhgkr2q1e"/><line x1="2.75" x2="21.25" y1="21" y2="21"/><line x1="12" x2="12" y1="3" y2="21"/><path class="lgdgcxb8h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sliding-door" {...props}></Icon>
