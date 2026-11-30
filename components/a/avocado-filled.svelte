<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/b/b4kxtotts.css';
import '../../css/y/yetb_rehr.css';
import '../../css/b/bml0adb0x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGFlUPrbml" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="b4kxtotts"/></mask><g mask="url(#SVGFlUPrbml)"><path class="yetb_rehr"/><path class="bml0adb0x"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:avocado-filled" {...props}></Icon>
