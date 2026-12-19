<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/k/k865jjb1s.css';
import '../../css/t/th7sllp8o.css';
import '../../css/s/saga-gbhu.css';
import '../../css/o/o0_jbabtw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="k865jjb1s"/><path class="th7sllp8o"/><path class="saga-gbhu"/><path class="o0_jbabtw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:empty-wallet-outline" {...props}></Icon>
