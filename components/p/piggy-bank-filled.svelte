<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/z/zh9z97bjc.css';
import '../../css/a/awtki5upe.css';
import '../../css/j/jz-x-kbks.css';
import '../../css/n/nkze_5bra.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGJxLLJddM" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="zh9z97bjc"/></mask><g mask="url(#SVGJxLLJddM)"><path class="awtki5upe"/><path class="jz-x-kbks"/></g><path class="nkze_5bra"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:piggy-bank-filled" {...props}></Icon>
