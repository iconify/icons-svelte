<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qvgjtvbsl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qvgjtvbsl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:room-voice-isolation-solid" {...props}></Icon>
