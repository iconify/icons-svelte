<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d8hfa5bae.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d8hfa5bae"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flag-pointed-star" {...props}></Icon>
