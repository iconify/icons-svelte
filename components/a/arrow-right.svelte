<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pod92ibzj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pod92ibzj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:arrow-right" {...props}></Icon>
