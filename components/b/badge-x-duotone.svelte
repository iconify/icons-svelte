<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n8j4qgbdl.css';
import '../../css/t/tr74rdbxv.css';
import '../../css/b/bkld-n_gm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n8j4qgbdl"/><path class="n8j4qgbdl"/><path class="tr74rdbxv"/><path class="bkld-n_gm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:badge-x-duotone" {...props}></Icon>
