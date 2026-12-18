<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mr-vn2wud.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mr-vn2wud"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:pilcrow" {...props}></Icon>
