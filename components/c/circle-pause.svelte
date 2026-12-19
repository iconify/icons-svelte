<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l-y09ccgx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l-y09ccgx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-pause" {...props}></Icon>
