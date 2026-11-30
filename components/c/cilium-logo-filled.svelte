<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/v/vzz36yelz.css';
import '../../css/q/qarlowbia.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGwoHSJcGk" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path transform="matrix(.62 0 0 .62 4.56 4.56)" class="vzz36yelz"/></mask><rect mask="url(#SVGwoHSJcGk)" class="qarlowbia"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cilium-logo-filled" {...props}></Icon>
