<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ldws8bmom.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ldws8bmom"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:format-circle-bold" {...props}></Icon>
