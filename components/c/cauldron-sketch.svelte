<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/a/a8ou4_b4k.css';
import '../../css/j/j1vdambka.css';
import '../../css/z/z2okalj3g.css';
import '../../css/f/fojf3tbgd.css';
import '../../css/l/ll264sl0c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="a8ou4_b4k"/><path class="j1vdambka wm-k"/><path class="wm-k z2okalj3g"/><path class="fojf3tbgd wm-a"/><path class="ll264sl0c wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:cauldron-sketch" {...props}></Icon>
