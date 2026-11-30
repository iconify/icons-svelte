<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/d/dfwdacujx.css';
import '../../css/p/pvhw9nbov.css';
import '../../css/f/f-2uinjmn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGlSiPASKy" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="dfwdacujx"/></mask><g mask="url(#SVGlSiPASKy)"><path class="pvhw9nbov"/><path class="f-2uinjmn"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:scratch-blocks-filled" {...props}></Icon>
