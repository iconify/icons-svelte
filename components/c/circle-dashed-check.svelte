<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f7rmav4yf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f7rmav4yf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-check" {...props}></Icon>
