<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ll_2g0cmc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ll_2g0cmc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-down-left" {...props}></Icon>
