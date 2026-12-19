<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m3l-_jljr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m3l-_jljr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:picture-in-picture-simple" {...props}></Icon>
