<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bbbwu_b5p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bbbwu_b5p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:alwaysdata-logo" {...props}></Icon>
