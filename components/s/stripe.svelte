<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hv0cqz40k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hv0cqz40k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:stripe" {...props}></Icon>
