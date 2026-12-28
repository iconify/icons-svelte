<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i_u8_vqla.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i_u8_vqla"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token:npc" {...props}></Icon>
