<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w04frwmve.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w04frwmve"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:arrow-big-right" {...props}></Icon>
