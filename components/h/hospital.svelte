<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q4ozrq93u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q4ozrq93u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hospital" {...props}></Icon>
