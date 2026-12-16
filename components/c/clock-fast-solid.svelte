<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mhu7z1ban.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mhu7z1ban"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:clock-fast-solid" {...props}></Icon>
