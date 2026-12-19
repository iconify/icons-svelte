<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mrqo1e4cf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mrqo1e4cf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:star-8-star" {...props}></Icon>
