<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/is1hyxbgx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="is1hyxbgx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:bone" {...props}></Icon>
