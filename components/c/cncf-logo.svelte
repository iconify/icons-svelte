<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuofedb9k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cuofedb9k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cncf-logo" {...props}></Icon>
