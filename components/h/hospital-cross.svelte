<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a-x2mjb-k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a-x2mjb-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:hospital-cross" {...props}></Icon>
