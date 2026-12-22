<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/b/bn4g8ibtm.css';
import '../../css/b/blla-kmuz.css';
import '../../css/j/jjjjv2bnc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="bn4g8ibtm"/><path class="blla-kmuz"/><path class="jjjjv2bnc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:file-terminal" {...props}></Icon>
