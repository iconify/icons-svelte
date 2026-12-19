<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uigpvacqs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uigpvacqs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:switch-square-to-close" {...props}></Icon>
