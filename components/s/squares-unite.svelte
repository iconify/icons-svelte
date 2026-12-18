<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qq35-xbin.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qq35-xbin"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:squares-unite" {...props}></Icon>
