<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j44u0-bqx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j44u0-bqx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:wifi-full" {...props}></Icon>
