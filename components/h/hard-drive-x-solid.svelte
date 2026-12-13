<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ki_2b6dfj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ki_2b6dfj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:hard-drive-x-solid" {...props}></Icon>
