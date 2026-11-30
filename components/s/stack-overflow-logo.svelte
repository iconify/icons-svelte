<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cgtylp9uc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cgtylp9uc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:stack-overflow-logo" {...props}></Icon>
