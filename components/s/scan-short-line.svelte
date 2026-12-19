<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lr1-rmmuy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lr1-rmmuy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:scan-short-line" {...props}></Icon>
