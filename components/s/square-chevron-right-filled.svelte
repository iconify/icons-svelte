<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/b/b8cotgzfj.css';
import '../../css/m/m0w9ellyr.css';
import '../../css/i/irrffbcbq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGnQBtid2J" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="b8cotgzfj"/></mask><g mask="url(#SVGnQBtid2J)"><path class="m0w9ellyr"/><path class="irrffbcbq"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-chevron-right-filled" {...props}></Icon>
