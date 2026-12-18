<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/agb_ilbug.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="6.5" x2="6.5" y1="3" y2="21"/><line x1="17.5" x2="17.5" y1="3" y2="21"/><line x1="6.5" x2="17.5" y1="14" y2="14"/><path class="agb_ilbug"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:goalpost" {...props}></Icon>
