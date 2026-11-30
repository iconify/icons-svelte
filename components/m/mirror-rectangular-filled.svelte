<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/v/v6x7abb9x.css';
import '../../css/f/funw0k0me.css';
import '../../css/w/w419hbcof.css';
import '../../css/a/aehrlhbbr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGBiTDwdNP" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="v6x7abb9x"/><path class="funw0k0me"/></mask><g mask="url(#SVGBiTDwdNP)"><path class="w419hbcof"/><path class="aehrlhbbr"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mirror-rectangular-filled" {...props}></Icon>
