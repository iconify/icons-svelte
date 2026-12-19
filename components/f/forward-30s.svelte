<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j8tx_b_hk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j8tx_b_hk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:forward-30s" {...props}></Icon>
