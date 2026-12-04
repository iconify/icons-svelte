<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fv9v8_w8f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fv9v8_w8f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:hands-folded" {...props}></Icon>
