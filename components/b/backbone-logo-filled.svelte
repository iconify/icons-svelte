<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/q/qynwi0bne.css';
import '../../css/q/qarlowbia.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGxtrdAdpp" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path transform="matrix(.62 0 0 .62 4.56 4.56)" class="qynwi0bne"/></mask><rect mask="url(#SVGxtrdAdpp)" class="qarlowbia"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:backbone-logo-filled" {...props}></Icon>
