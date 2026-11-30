<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/d/du5vbwh2u.css';
import '../../css/d/dmpoy2wja.css';
import '../../css/p/piuju_m8o.css';
import '../../css/d/danfipb2t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGo5DnXdMU" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="du5vbwh2u"/></mask><g mask="url(#SVGo5DnXdMU)"><path class="dmpoy2wja"/><path class="piuju_m8o"/></g><path class="danfipb2t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:timer-filled" {...props}></Icon>
