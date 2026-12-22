<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dem--3bdf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dem--3bdf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:arrow-up-right" {...props}></Icon>
