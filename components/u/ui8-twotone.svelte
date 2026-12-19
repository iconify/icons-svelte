<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/c/c79r64b3x.css';
import '../../css/a/a3r5lt62a.css';
import '../../css/e/ewydn_b4h.css';
import '../../css/i/i3nro56ck.css';
import '../../css/x/x9vgz1yna.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="c79r64b3x"/><path class="a3r5lt62a"/><path class="ewydn_b4h"/><path class="i3nro56ck"/><path class="x9vgz1yna"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ui8-twotone" {...props}></Icon>
