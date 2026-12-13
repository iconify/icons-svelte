<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/ri5x1mbmc.css';
import '../../css/o/owms0752w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ri5x1mbmc secondary"/><path class="owms0752w primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:slack-duo" {...props}></Icon>
