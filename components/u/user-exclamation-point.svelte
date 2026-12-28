<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d2-le-s-g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d2-le-s-g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:user-exclamation-point" {...props}></Icon>
