<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/h/hx8b6tymd.css';
import '../../css/g/gws1ttb1k.css';
import '../../css/i/icj2mem8n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="hx8b6tymd"/><path class="gws1ttb1k"/><path class="icj2mem8n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:sixteenth-notes-duotone" {...props}></Icon>
