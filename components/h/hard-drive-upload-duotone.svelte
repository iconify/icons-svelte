<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/w/w911r0bgs.css';
import '../../css/d/du9_k7b_y.css';
import '../../css/p/pk2m637zf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="w911r0bgs"/><path class="du9_k7b_y"/><path class="pk2m637zf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:hard-drive-upload-duotone" {...props}></Icon>
