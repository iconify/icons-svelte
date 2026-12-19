<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p_pemjamz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p_pemjamz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-arrow-in-center-down" {...props}></Icon>
