<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/x_3l3pbhh.css';
import '../../css/f/fz_kb7b0z.css';
import '../../css/h/h4wv30brt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x_3l3pbhh"/><circle class="fz_kb7b0z"/><circle class="h4wv30brt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:eyes" {...props}></Icon>
