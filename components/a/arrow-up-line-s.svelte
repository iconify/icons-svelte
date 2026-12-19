<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rnk0uwbjg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rnk0uwbjg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-up-line-s" {...props}></Icon>
