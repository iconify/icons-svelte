<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/g/gj94accna.css';
import '../../css/z/zex0hub5y.css';
import '../../css/u/utm_nybnz.css';
import '../../css/k/kgj-2cc9w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGRnwvabUH" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="gj94accna"/><path class="zex0hub5y"/></mask><g mask="url(#SVGRnwvabUH)"><path class="utm_nybnz"/><path class="kgj-2cc9w"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:receipt-filled" {...props}></Icon>
