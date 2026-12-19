<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qzmw0yvyu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qzmw0yvyu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-right-2-outline" {...props}></Icon>
