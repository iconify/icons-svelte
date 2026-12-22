<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jypvo646i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jypvo646i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:moon" {...props}></Icon>
