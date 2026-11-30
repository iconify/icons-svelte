<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g17_m1xpb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g17_m1xpb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:arrow-up-left" {...props}></Icon>
