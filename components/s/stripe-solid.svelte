<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tjp0tbbwc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tjp0tbbwc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:stripe-solid" {...props}></Icon>
