<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e70wu0bxr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e70wu0bxr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tablet-smartphone" {...props}></Icon>
