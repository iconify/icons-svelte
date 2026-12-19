<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vtwrtdbsf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vtwrtdbsf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:quatrefoil-straight-cross-horiz" {...props}></Icon>
