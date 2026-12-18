<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/os7_yv9mf.css';
import '../../css/s/spapblb_s.css';
import '../../css/k/kl2x9obnz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="os7_yv9mf"/><circle class="spapblb_s"/><path class="kl2x9obnz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:geotag" {...props}></Icon>
