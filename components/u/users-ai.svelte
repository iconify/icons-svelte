<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ila_uvmft.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ila_uvmft"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:users-ai" {...props}></Icon>
