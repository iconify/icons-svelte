<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zhm6n4tgp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zhm6n4tgp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:audio-waveform" {...props}></Icon>
