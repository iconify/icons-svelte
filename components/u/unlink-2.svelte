<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kwah8vbrj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kwah8vbrj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:unlink-2" {...props}></Icon>
