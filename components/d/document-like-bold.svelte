<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u265uzbti.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u265uzbti"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-like-bold" {...props}></Icon>
