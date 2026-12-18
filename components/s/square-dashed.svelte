<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/ze0b-btwc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ze0b-btwc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:square-dashed" {...props}></Icon>
