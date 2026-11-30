<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/f/f90q8oi8t.css';
import '../../css/z/zgn6-1bta.css';
import '../../css/e/e14kgybxc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGTZnfBeqC" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="f90q8oi8t"/></mask><g mask="url(#SVGTZnfBeqC)"><path class="zgn6-1bta"/></g><path class="e14kgybxc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ear-filled" {...props}></Icon>
