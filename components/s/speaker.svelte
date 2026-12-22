<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/e/e44et5blo.css';
import '../../css/s/s2psbgb8w.css';
import '../../css/k/kqss-gjzt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="e44et5blo"/><path class="s2psbgb8w"/><path class="kqss-gjzt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:speaker" {...props}></Icon>
