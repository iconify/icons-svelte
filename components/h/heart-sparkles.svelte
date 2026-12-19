<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zsdxkl04o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zsdxkl04o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:heart-sparkles" {...props}></Icon>
