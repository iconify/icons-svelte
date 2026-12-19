<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nfzabeb-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nfzabeb-m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-double-down-right" {...props}></Icon>
