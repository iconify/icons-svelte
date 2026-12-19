<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i8m1jtrrw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i8m1jtrrw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-pen" {...props}></Icon>
