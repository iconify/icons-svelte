<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h69khy9ca.css';
import '../../css/a/anzur7mth.css';
import '../../css/m/mpjdm200q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h69khy9ca"/><path class="anzur7mth"/><path class="mpjdm200q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:clef-alto" {...props}></Icon>
