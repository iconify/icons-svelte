<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hps4ybcda.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hps4ybcda wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:avatar-dino-gloss" {...props}></Icon>
