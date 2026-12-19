<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e55na7bph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e55na7bph"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:traffic-sign-straight-curve-left" {...props}></Icon>
