<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l_mfnq39p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l_mfnq39p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:space" {...props}></Icon>
