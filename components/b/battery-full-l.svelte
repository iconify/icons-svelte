<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y8q0qmdwj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y8q0qmdwj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-full-l" {...props}></Icon>
