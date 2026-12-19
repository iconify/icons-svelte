<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/toi6iltpf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="toi6iltpf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-last-week" {...props}></Icon>
