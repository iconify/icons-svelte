<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c7nohkbhg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c7nohkbhg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-recycle-dot-2" {...props}></Icon>
