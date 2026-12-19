<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wjuv5nbkc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wjuv5nbkc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:forward-10s" {...props}></Icon>
