<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/w/wjkhyxbjo.css';
import '../../css/m/murt-7udv.css';
import '../../css/r/rbu63mbgy.css';
import '../../css/v/vdre5g_ef.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGv7h4HeXD" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="wjkhyxbjo"/><path class="murt-7udv"/></mask><g mask="url(#SVGv7h4HeXD)"><path class="rbu63mbgy"/><path class="vdre5g_ef"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder-down-filled" {...props}></Icon>
