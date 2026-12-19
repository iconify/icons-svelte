<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s0l4qlbmd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s0l4qlbmd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:maker-mkr-bold" {...props}></Icon>
