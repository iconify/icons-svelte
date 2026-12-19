<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bu5zmvo_j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bu5zmvo_j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-clapperboard" {...props}></Icon>
