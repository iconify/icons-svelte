<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u99ujhb9d.css';
import '../../css/h/hm1dg8bft.css';
import '../../css/z/ze8ere4hv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u99ujhb9d"/><path class="hm1dg8bft"/><path class="ze8ere4hv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hot-reload" {...props}></Icon>
