<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g_-_5ubnk.css';
import '../../css/g/gqu9f-bjl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g_-_5ubnk"/><path class="gqu9f-bjl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:video-call-contrast" {...props}></Icon>
