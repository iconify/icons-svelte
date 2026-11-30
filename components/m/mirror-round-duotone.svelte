<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vmk7neyay.css';
import '../../css/j/ju7v7klts.css';
import '../../css/o/oiu-3i4pj.css';
import '../../css/y/y6y_ajbni.css';
import '../../css/u/uadefenvd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vmk7neyay"/><path class="ju7v7klts"/><path class="oiu-3i4pj"/><path class="y6y_ajbni"/><path class="uadefenvd"/><path class="vmk7neyay"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mirror-round-duotone" {...props}></Icon>
