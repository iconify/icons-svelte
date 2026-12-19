<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fo4k_1i8k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fo4k_1i8k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-excel" {...props}></Icon>
