<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l2ed6bcyx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l2ed6bcyx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:align-vertical-distribute-center" {...props}></Icon>
