<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v40x-ab4f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v40x-ab4f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:4-circles-link" {...props}></Icon>
