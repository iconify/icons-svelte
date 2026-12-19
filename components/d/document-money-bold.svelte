<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c99s65n5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c99s65n5r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-money-bold" {...props}></Icon>
