<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/spsgh6gal.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="spsgh6gal"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:game-ai" {...props}></Icon>
