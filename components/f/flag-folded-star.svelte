<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/woy0fwykm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="woy0fwykm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flag-folded-star" {...props}></Icon>
