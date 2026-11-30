<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mrh-3bb0n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mrh-3bb0n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:eighth-note-plus-solid" {...props}></Icon>
