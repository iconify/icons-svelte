<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gdcidybeq.css';
import '../../css/y/yyhqvcchl.css';
import '../../css/l/l4qvocrek.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gdcidybeq"/><path class="yyhqvcchl"/><path class="gdcidybeq"/><path class="l4qvocrek"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pipette-duotone" {...props}></Icon>
