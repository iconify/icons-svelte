<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cp0-_mc1k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cp0-_mc1k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cigarette-diagonal" {...props}></Icon>
