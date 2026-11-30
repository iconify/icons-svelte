<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cobry9b-j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cobry9b-j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:star-half" {...props}></Icon>
