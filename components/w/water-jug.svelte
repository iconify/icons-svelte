<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c7wrigdjf.css';
import '../../css/m/mib1wlb4d.css';
import '../../css/y/y1qglvs0d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c7wrigdjf"/><path class="mib1wlb4d"/><path class="y1qglvs0d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:water-jug" {...props}></Icon>
