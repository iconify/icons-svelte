<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/ho3xuacgn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ho3xuacgn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:timer-slash-bold" {...props}></Icon>
