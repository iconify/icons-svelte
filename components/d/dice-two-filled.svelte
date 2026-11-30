<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/g/gcid5bzme.css';
import '../../css/x/xaws6e72c.css';
import '../../css/m/m0w9ellyr.css';
import '../../css/i/irrffbcbq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGzMYzL7Af" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="gcid5bzme"/><path class="xaws6e72c"/></mask><g mask="url(#SVGzMYzL7Af)"><path class="m0w9ellyr"/><path class="irrffbcbq"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dice-two-filled" {...props}></Icon>
