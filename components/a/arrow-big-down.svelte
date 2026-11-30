<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kcc459o0y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kcc459o0y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:arrow-big-down" {...props}></Icon>
