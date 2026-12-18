<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zxl45ob-s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zxl45ob-s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:arrow-right" {...props}></Icon>
