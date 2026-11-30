<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m2yl7cc0e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m2yl7cc0e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:star" {...props}></Icon>
