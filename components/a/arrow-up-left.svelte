<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/km5-b6byx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="km5-b6byx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-up-left" {...props}></Icon>
