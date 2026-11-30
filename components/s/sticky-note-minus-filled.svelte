<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/j/j8u59ubth.css';
import '../../css/k/k3f-m-b1o.css';
import '../../css/j/j2mr_t40m.css';
import '../../css/o/ogac021hk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGVo50qeXX" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="j8u59ubth"/></mask><g mask="url(#SVGVo50qeXX)"><path class="k3f-m-b1o"/></g><path class="j2mr_t40m"/><path class="ogac021hk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sticky-note-minus-filled" {...props}></Icon>
