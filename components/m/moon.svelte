<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vixc4pb5g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vixc4pb5g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:moon" {...props}></Icon>
