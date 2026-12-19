<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/q/qyntkabje.css';
import '../../css/c/cz44gmbhw.css';
import '../../css/k/kshzaeabg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qyntkabje"/><path class="cz44gmbhw"/><path class="kshzaeabg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:timer-start-bold" {...props}></Icon>
