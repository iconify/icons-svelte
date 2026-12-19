<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/h6cat9sod.css';
import '../../css/d/dkjkxe2as.css';
import '../../css/i/ima4ofbqe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="h6cat9sod"/><path class="dkjkxe2as"/><path class="ima4ofbqe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:card-remove-2-bulk" {...props}></Icon>
