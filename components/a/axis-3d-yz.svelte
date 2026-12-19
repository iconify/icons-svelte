<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/giluix46m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="giluix46m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:axis-3d-yz" {...props}></Icon>
