<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/j/jatt2wbhy.css';
import '../../css/u/u-gg4zble.css';
import '../../css/q/q02n-l0zl.css';
import '../../css/q/qarlowbia.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGUFU1dcqt" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><g class="jatt2wbhy"><path transform="matrix(.62 0 0 .62 4.56 4.56)" class="u-gg4zble"/><path transform="matrix(.62 0 0 .62 4.56 4.56)" class="q02n-l0zl"/></g></mask><rect mask="url(#SVGUFU1dcqt)" class="qarlowbia"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:check-double-filled" {...props}></Icon>
