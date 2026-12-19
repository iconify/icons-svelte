<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zyoaknb8d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zyoaknb8d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:skip-back" {...props}></Icon>
