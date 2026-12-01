<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/peirh2ohd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="peirh2ohd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:ruler-3-filled" {...props}></Icon>
