<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wawufqbml.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wawufqbml"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:device-3d-camera-filled" {...props}></Icon>
