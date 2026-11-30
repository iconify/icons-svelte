<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/k/kdank86vw.css';
import '../../css/b/bgi2icbih.css';
import '../../css/a/a7uedbc4n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVG2woZTdfS" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="kdank86vw"/></mask><g mask="url(#SVG2woZTdfS)"><path class="bgi2icbih"/><path class="a7uedbc4n"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mouse-filled" {...props}></Icon>
