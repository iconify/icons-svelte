<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f5t9gwb9j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f5t9gwb9j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-trending-down" {...props}></Icon>
