<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eu2qwtw3q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eu2qwtw3q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-image-arrow-down" {...props}></Icon>
