<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j_7h3rboa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j_7h3rboa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-star" {...props}></Icon>
