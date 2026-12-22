<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/f/fqyfho74k.css';
import '../../css/t/tonma5b3k.css';
import '../../css/t/t5yxswapk.css';
import '../../css/v/vgl9q3w3w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="fqyfho74k"/><path class="tonma5b3k"/><path class="t5yxswapk"/><path class="vgl9q3w3w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:radar" {...props}></Icon>
