<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rdg_6sbsq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rdg_6sbsq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:vibe-coding" {...props}></Icon>
