<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/v/vntwm7caw.css';
import '../../css/i/iddxmebap.css';
import '../../css/t/ty-zitbel.css';
import '../../css/i/ig-kolbmk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="vntwm7caw"/><path class="iddxmebap"/><path class="ty-zitbel"/><path class="ig-kolbmk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:user-round-stethoscope-duotone" {...props}></Icon>
