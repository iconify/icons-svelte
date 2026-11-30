<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/p/ph7zxibhf.css';
import '../../css/z/z8pl0nviv.css';
import '../../css/k/ka0oydbdt.css';
import '../../css/o/oge_lhbou.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGNC72ObnG" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="ph7zxibhf"/><path class="z8pl0nviv"/></mask><g mask="url(#SVGNC72ObnG)"><path class="ka0oydbdt"/><path class="oge_lhbou"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:file-warning-filled" {...props}></Icon>
