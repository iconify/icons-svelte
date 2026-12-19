<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ed4joi4mr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ed4joi4mr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-close" {...props}></Icon>
