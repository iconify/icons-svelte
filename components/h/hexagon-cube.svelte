<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/js07gjbcu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="js07gjbcu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-cube" {...props}></Icon>
