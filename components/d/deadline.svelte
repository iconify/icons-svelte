<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kxy0-7b0m.css';
import '../../css/q/q3qqv6bvv.css';
import '../../css/d/d4cxdznnr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="kxy0-7b0m"/><path class="q3qqv6bvv"/><line x1="20.5" x2="20.5" y1="3.5" y2="20.5"/><path class="d4cxdznnr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:deadline" {...props}></Icon>
