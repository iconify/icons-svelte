<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/afhg0nitl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="afhg0nitl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rye-logo" {...props}></Icon>
