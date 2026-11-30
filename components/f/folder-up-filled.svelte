<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/w/wjkhyxbjo.css';
import '../../css/t/tdit9yb7l.css';
import '../../css/r/rbu63mbgy.css';
import '../../css/v/vdre5g_ef.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGJvGU0bAJ" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="wjkhyxbjo"/><path class="tdit9yb7l"/></mask><g mask="url(#SVGJvGU0bAJ)"><path class="rbu63mbgy"/><path class="vdre5g_ef"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder-up-filled" {...props}></Icon>
