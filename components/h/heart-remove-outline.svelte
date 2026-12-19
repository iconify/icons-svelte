<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/l72_67bvi.css';
import '../../css/r/r9k3ijbww.css';
import '../../css/c/cnpwz0bsg.css';
import '../../css/v/vagagtm_r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="l72_67bvi"/><path class="r9k3ijbww"/><path class="cnpwz0bsg"/><path class="vagagtm_r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:heart-remove-outline" {...props}></Icon>
