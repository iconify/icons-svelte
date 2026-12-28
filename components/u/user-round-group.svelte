<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z0uk2wzjz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z0uk2wzjz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:user-round-group" {...props}></Icon>
