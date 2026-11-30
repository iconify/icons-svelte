<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/i/iizyktbds.css';
import '../../css/s/s4haxzbkg.css';
import '../../css/h/h2inks1qd.css';
import '../../css/t/t50u13bhc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVG0YvCKcRG" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="iizyktbds"/><path class="s4haxzbkg"/></mask><g mask="url(#SVG0YvCKcRG)"><path class="h2inks1qd"/><path class="t50u13bhc"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cuboid-filled" {...props}></Icon>
