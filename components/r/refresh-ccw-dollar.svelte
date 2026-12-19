<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipso_6cvu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ipso_6cvu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:refresh-ccw-dollar" {...props}></Icon>
