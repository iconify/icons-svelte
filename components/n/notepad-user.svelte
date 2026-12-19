<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hureltbnn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hureltbnn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:notepad-user" {...props}></Icon>
