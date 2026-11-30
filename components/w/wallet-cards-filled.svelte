<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/o/o-39ytbeo.css';
import '../../css/k/k7-6q3bzv.css';
import '../../css/m/m0w9ellyr.css';
import '../../css/i/irrffbcbq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGd1vVwdeI" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="o-39ytbeo"/><path class="k7-6q3bzv"/></mask><g mask="url(#SVGd1vVwdeI)"><path class="m0w9ellyr"/><path class="irrffbcbq"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:wallet-cards-filled" {...props}></Icon>
