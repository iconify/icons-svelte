<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r018onb6u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r018onb6u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:home-door-open" {...props}></Icon>
