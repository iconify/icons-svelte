<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/a895zszpv.css';
import '../../css/n/n24nne2jv.css';
import '../../css/h/hq10jl7ff.css';
import '../../css/l/ll2c732-n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="a895zszpv"/><path class="n24nne2jv"/><path class="hq10jl7ff"/><path class="ll2c732-n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:circle-arrow-out-up-left-duotone" {...props}></Icon>
